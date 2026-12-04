# ModPod C++ lessons: hand-off for a local Claude Code session

Paste this whole file as the first message of a Claude Code session started in the project folder on Windows (or point the session at this file). It brings the new session up to speed on the coding lessons from the cloud session.

## Who I am and how to teach me

- A hobbyist. I code mainly in C++ (self-described as not strong), I'm familiar with OOP, and I'm into music, acoustics, speaker design and DIY.
- We're building the **native C++ version of ModPod** (a "MOD CDJ": a DJ deck for tracker files) for a Raspberry Pi. It's taught **lesson by lesson**: explain the concepts and *why*, give small steps, I type the code myself, then review what I paste and point out bugs and their reasons. Don't silently write the whole project for me.
- Before any destructive command (`rm -rf`, etc.), **`ls` the target first and confirm**. I lost my project folder once by deleting through the container mount (recovered everything except `WavWriter.cpp`).
- Strongly recommended next, before more code: **set up git for the project** (and a private GitHub remote as a backup).

## Environment (important quirks)

- Windows PC. The project folder is `D:\ModPlayer\Software` (my code is in it, possibly in a `core` subfolder; check).
- Docker Compose service `pi`, container `modplayer-pi-dev`, image built from my Dockerfile: `debian:trixie`, `platform: linux/arm64` (QEMU emulation, so slow). Packages: build-essential, cmake, gdb, pkg-config, git, curl, clangd, python3, alsa-utils, libasound2-dev, libopenmpt-dev, libxmp-dev, libsdl2-dev. User `pi`. Compose mounts `.` → `/workspace`.
- **Build in the container's own filesystem: `cmake -S /workspace[/core] -B /home/pi/build`**. NOT `/workspace/build`: git/FetchContent fails on the Windows-shared folder, and it's slow. My VSCodium Ctrl+Shift+B task (`.vscode/tasks.json`) may still point at `/workspace/build`; fix it to `/home/pi/build`.
- A `rm -rf` inside `/workspace` deletes the Windows files directly (no Recycle Bin).
- There's no sound card in the container: we "play" by writing WAV files that I listen to on Windows.
- Editor: VSCodium plus the clangd extension, running clangd **inside the container**. `.vscode/settings.json`:
  ```json
  {
    "clangd.path": "docker",
    "clangd.arguments": [
      "exec", "-i", "modplayer-pi-dev", "clangd",
      "--path-mappings=d:/ModPlayer/Software=/workspace",
      "--compile-commands-dir=/home/pi/build",
      "--background-index", "--header-insertion=never"
    ],
    "clangd.checkUpdates": false
  }
  ```
  The path mapping must use a lowercase `d:` and forward slashes. A new `.cpp` must exist **and** be in `add_executable`, then re-configure, before clangd knows about it.
- Hardware design is discussed in a separate session ("ModPod hardware design"), so keep this one about code.

## Project state (files)

`CMakeLists.txt`, `core.cpp` (main/test script), `WavWriter.h/.cpp`, `Deck.h/.cpp`, and soon `MasterTempo.h/.cpp`.

Lessons done so far:
1. CMake basics, `main`/argc/argv, exit codes.
2. Reading a file into `std::vector<std::uint8_t>`; magic bytes (`M.K.` at 1080).
3. Loading with `openmpt::module`, exceptions, metadata, patterns and orders.
4. The audio loop: sample/frame/block, a peak meter, a realtime-speed timer.
5. Writing a WAV (little-endian helpers, 44-byte header, placeholder header and fix-up).
6. The `WavWriter` class (RAII: the destructor fixes the header; created ONCE, outside the loop).
7. The `Deck` class: `unique_ptr<openmpt::module>`, "load on the side then swap", render always fills the block, tempo stored in the deck.
8. Cue/seek: the `ended_` flag, `order()`/`row()`, two-step `seek` (`set_position_order_row` returns seconds → `set_position_seconds`, so state is rebuilt), `setCue`/`returnToCue`/`pressCue` (playing or ended → return; paused → set). `play()` must check `!ended_`.
9. Loops: row-accurate rendering. Predict frames left in the row (`speed * 2.5/(tempo2*tempo_) * sr`), render to 4 frames before it, then 1 frame at a time. `onNewRow()` counts loop rows and jumps with `set_position_order_row` only (keeps state, seamless). `startLoop(beats)` snaps to the beat via `row % kRowsPerBeat` and pre-counts. `halveLoop` (`/= 2`, min 1 row) and `doubleLoop` (`*= 2`). Loop period measured constant (46081 frames for 2 beats in the demo).

**Current lesson: master tempo** (Signalsmith Stretch 1.4.0 via FetchContent). The CMake is updated. Configure failed only because the build dir was `/workspace/build`; re-configure into `/home/pi/build` with `-DFETCHCONTENT_QUIET=OFF`. I haven't typed the master-tempo code yet. The design is "vinyl" playback (`play.tempo_factor` and `play.pitch_factor` both = tempo), then the stretcher transposes by `1/tempo`. **Prime** the stretcher after every load, seek and keylock-on (`reset`, then render `outputSeekLength(1)` frames ahead, then `outputSeek`), so there is no latency. Render is split into `render` (pause/end/MT) and `renderSource` (raw song with row tracking, ignores pause). Members must be declared after `sampleRate_` (initialisation order). Verified results: pitch centroid ratio vinyl 1.22, MT 1.02; 0-frame offset after priming; MT costs ~5–8x the CPU of playback.

Planned after: git setup → finish master tempo → live sound with SDL2 (needs a real Pi or WSL audio) or a pattern view; later Pico MIDI controls.

## Reference code for the master tempo lesson (verified to build and run)

### CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.24)
project(modpod CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

find_package(PkgConfig REQUIRED)
pkg_check_modules(OPENMPT REQUIRED IMPORTED_TARGET libopenmpt)

include(FetchContent)
FetchContent_Declare(
  signalsmith-stretch
  GIT_REPOSITORY https://github.com/Signalsmith-Audio/signalsmith-stretch.git
  GIT_TAG        1.4.0
  GIT_SHALLOW    ON
)
FetchContent_MakeAvailable(signalsmith-stretch)

add_executable(modpod core.cpp Deck.cpp MasterTempo.cpp WavWriter.cpp)
target_link_libraries(modpod PRIVATE PkgConfig::OPENMPT signalsmith-stretch)
target_compile_options(modpod PRIVATE -Wall -Wextra)
```

### MasterTempo.h
```cpp
#pragma once

#include <signalsmith-stretch/signalsmith-stretch.h>

#include <cstddef>
#include <vector>

// Master tempo ("key lock"): shifts the pitch of a stereo stream without
// changing its length. The deck plays vinyl-style (faster = higher), and this
// shifts it back down, so the tempo changes but the key doesn't.
class MasterTempo {
public:
    MasterTempo(int sampleRate, std::size_t maxFrames);

    void setPitch(double factor);   // 1.0 = unchanged, 0.5 = an octave down

    // Clear everything it remembers (call after a jump).
    void reset();

    // How many input frames prime() wants.
    std::size_t primeLength() const;

    // After reset(): feed it the audio that starts at the new position, so
    // the next process() call outputs that position with no delay.
    void prime(float* left, float* right, std::size_t frames);

    // Shift `frames` frames in place (left/right are input AND output).
    void process(float* left, float* right, std::size_t frames);

private:
    signalsmith::stretch::SignalsmithStretch<float> stretch_;
    std::vector<float> inLeft_;
    std::vector<float> inRight_;
};
```

### MasterTempo.cpp
```cpp
#include "MasterTempo.h"

#include <algorithm>

MasterTempo::MasterTempo(int sampleRate, std::size_t maxFrames)
    : inLeft_(maxFrames), inRight_(maxFrames) {
    // 2 channels; analyse 60 ms windows every 15 ms. Smaller = less delay, slightly rougher sound.
    stretch_.configure(2, sampleRate * 60 / 1000, sampleRate * 15 / 1000);
}

void MasterTempo::setPitch(double factor) {
    stretch_.setTransposeFactor(static_cast<float>(factor));
}

void MasterTempo::reset() {
    stretch_.reset();
}

std::size_t MasterTempo::primeLength() const {
    return static_cast<std::size_t>(stretch_.outputSeekLength(1.0f));
}

void MasterTempo::prime(float* left, float* right, std::size_t frames) {
    float* inputs[2] = {left, right};
    stretch_.outputSeek(inputs, static_cast<int>(frames));
}

void MasterTempo::process(float* left, float* right, std::size_t frames) {
    // The stretcher needs separate input and output buffers, so copy the input aside first.
    std::copy(left, left + frames, inLeft_.begin());
    std::copy(right, right + frames, inRight_.begin());

    float* inputs[2] = {inLeft_.data(), inRight_.data()};
    float* outputs[2] = {left, right};
    stretch_.process(inputs, static_cast<int>(frames), outputs, static_cast<int>(frames));
}
```

### Deck.h (reference; the lesson version, without halveLoop/doubleLoop which I wrote myself)
```cpp
#pragma once

#include "MasterTempo.h"

#include <libopenmpt/libopenmpt.hpp>

#include <cstddef>
#include <memory>
#include <string>
#include <vector>

// One deck, like one CDJ: holds a track and its transport state.
class Deck {
public:
    explicit Deck(int sampleRate);

    // Load a track. On failure returns false, fills `error`,
    // and keeps whatever was loaded before.
    bool load(const std::string& path, std::string& error);
    bool isLoaded() const;

    void play();
    void pause();
    bool isPlaying() const;
    bool isEnded() const;

    // Where are we? Tracker time is "order + row", like bar + beat.
    int order() const;
    int row() const;

    // Jump to the start of a row. Keeps play/pause as it was.
    void seek(int order, int row);

    // Cue point, CDJ style.
    void setCue();         // remember the current row
    void returnToCue();    // jump back to it and pause
    void pressCue();       // the CUE button: does the right one of the above

    // Loops, in rows. 4 rows = 1 beat in most tracker music.
    void startLoop(int beats);   // loop `beats` beats, starting at the current beat
    void exitLoop();
    bool isLooping() const;

    void setTempo(double factor);   // 1.0 = normal, 1.08 = +8%
    double tempo() const;

    // Master tempo (key lock): tempo changes without changing the key.
    void setKeylock(bool on);
    bool keylock() const;

    // Always fills all `frames`: silence when paused, empty or finished.
    void render(float* left, float* right, std::size_t frames);

    std::string title() const;
    std::string format() const;
    int channels() const;
    double durationSeconds() const;
    double positionSeconds() const;

private:
    int sampleRate_;
    std::unique_ptr<openmpt::module> mod_;
    bool playing_ = false;
    bool ended_ = false;
    int cueOrder_ = 0;
    int cueRow_ = 0;

    // Row tracking: which row we're in, and how far into it.
    int lastOrder_ = 0;
    int lastRow_ = 0;
    std::size_t framesIntoRow_ = 0;

    // The active loop.
    bool looping_ = false;
    int loopOrder_ = 0;
    int loopRow_ = 0;
    int loopLength_ = 0;   // in rows
    int loopCount_ = 0;    // rows of the loop already played

    static constexpr int kRowsPerBeat = 4;

    // Master tempo.
    static constexpr std::size_t kMaxBlock = 4096;   // biggest block render() handles in one go
    MasterTempo masterTempo_;
    bool keylock_ = false;
    std::vector<float> primeLeft_;
    std::vector<float> primeRight_;

    void applyTempo();
    void primeMasterTempo();
    std::size_t renderSource(float* left, float* right, std::size_t frames);

    std::size_t framesLeftInRow() const;
    void onNewRow();
    void resetRowTracking();
    double tempo_ = 1.0;
};
```

### Deck.cpp (reference)
```cpp
#include "Deck.h"

#include <algorithm>
#include <cstdint>
#include <filesystem>
#include <fstream>
#include <iterator>
#include <vector>

namespace {

std::vector<std::uint8_t> readFile(const std::string& path) {
    if (!std::filesystem::is_regular_file(path)) {
        return {};
    }
    std::ifstream file(path, std::ios::binary);
    if (!file) {
        return {};
    }
    std::vector<std::uint8_t> bytes(std::istreambuf_iterator<char>(file), {});
    return bytes;
}

} // namespace

Deck::Deck(int sampleRate)
    : sampleRate_(sampleRate), masterTempo_(sampleRate, kMaxBlock) {
    // Allocate the priming buffers once, up front, never during playback.
    primeLeft_.resize(masterTempo_.primeLength());
    primeRight_.resize(masterTempo_.primeLength());
}

bool Deck::load(const std::string& path, std::string& error) {
    const std::vector<std::uint8_t> bytes = readFile(path);
    if (bytes.empty()) {
        error = "can't read " + path;
        return false;
    }

    std::unique_ptr<openmpt::module> newMod;
    try {
        newMod = std::make_unique<openmpt::module>(bytes);
    } catch (const openmpt::exception& e) {
        error = std::string("not a tracker file: ") + e.what();
        return false;
    }

    mod_ = std::move(newMod);
    mod_->set_repeat_count(0);   // stop at the end instead of looping
    applyTempo();
    playing_ = false;
    ended_ = false;
    cueOrder_ = 0;     // a fresh track cues to its start, like a CDJ
    cueRow_ = 0;
    looping_ = false;
    resetRowTracking();
    primeMasterTempo();
    return true;
}

bool Deck::isLoaded() const { return mod_ != nullptr; }

void Deck::play() {
    if (mod_ && !ended_) {
        playing_ = true;
    }
}

void Deck::pause() { playing_ = false; }

bool Deck::isPlaying() const { return playing_; }

bool Deck::isEnded() const { return ended_; }

int Deck::order() const { return mod_ ? mod_->get_current_order() : 0; }
int Deck::row() const { return mod_ ? mod_->get_current_row() : 0; }

void Deck::seek(int order, int row) {
    if (!mod_) {
        return;
    }
    // Step 1: find out WHEN that row happens (this also moves there, roughly).
    const double seconds = mod_->set_position_order_row(order, row);
    // Step 2: seek by time, which replays the song up to there so tempo,
    // volumes and effects are exactly what they'd be if we'd played it.
    mod_->set_position_seconds(seconds);
    ended_ = false;
    looping_ = false;      // jumping somewhere else leaves the loop
    resetRowTracking();
    primeMasterTempo();
}

void Deck::setCue() {
    cueOrder_ = order();
    cueRow_ = row();
}

void Deck::returnToCue() {
    playing_ = false;
    seek(cueOrder_, cueRow_);
}

void Deck::setTempo(double factor) {
    tempo_ = std::clamp(factor, 0.5, 2.0);
    applyTempo();
}

void Deck::setKeylock(bool on) {
    if (on == keylock_) {
        return;
    }
    keylock_ = on;
    applyTempo();
    primeMasterTempo();   // start the shifter in step with the music
}

bool Deck::keylock() const { return keylock_; }

void Deck::applyTempo() {
    // Always play "vinyl style": faster AND higher, so long samples stay in time.
    if (mod_) {
        mod_->ctl_set_floatingpoint("play.tempo_factor", tempo_);
        mod_->ctl_set_floatingpoint("play.pitch_factor", tempo_);
    }
    // Master tempo then shifts the pitch back by the opposite amount.
    masterTempo_.setPitch(1.0 / tempo_);
}

void Deck::primeMasterTempo() {
    if (!mod_ || !keylock_) {
        return;
    }
    masterTempo_.reset();
    const std::size_t got = renderSource(primeLeft_.data(), primeRight_.data(), primeLeft_.size());
    masterTempo_.prime(primeLeft_.data(), primeRight_.data(), got);
}

double Deck::tempo() const { return tempo_; }

void Deck::render(float* left, float* right, std::size_t frames) {
    // Our master-tempo buffers have a fixed size, so do big requests in pieces.
    while (frames > kMaxBlock) {
        render(left, right, kMaxBlock);
        left += kMaxBlock;
        right += kMaxBlock;
        frames -= kMaxBlock;
    }

    if (!playing_ || !mod_) {
        std::fill(left, left + frames, 0.0f);
        std::fill(right, right + frames, 0.0f);
        return;
    }

    const std::size_t got = renderSource(left, right, frames);
    std::fill(left + got, left + frames, 0.0f);
    std::fill(right + got, right + frames, 0.0f);
    if (got < frames) {
        playing_ = false;   // reached the end of the song
    }

    if (keylock_) {
        masterTempo_.process(left, right, frames);
    }
}

std::size_t Deck::renderSource(float* left, float* right, std::size_t frames) {
    std::size_t done = 0;
    while (!ended_ && done < frames) {
        // Never render past the end of the current row in one go,
        // so we notice the exact frame a new row starts.
        std::size_t chunk = frames - done;
        const std::size_t rowLeft = framesLeftInRow();
        chunk = std::min(chunk, rowLeft > 4 ? rowLeft - 4 : std::size_t{1});

        const std::size_t got = mod_->read(sampleRate_, chunk, left + done, right + done);
        done += got;
        framesIntoRow_ += got;
        if (got < chunk) {
            ended_ = true;
            break;
        }
        if (mod_->get_current_order() != lastOrder_ || mod_->get_current_row() != lastRow_) {
            onNewRow();
        }
    }
    return done;
}

std::size_t Deck::framesLeftInRow() const {
    // A row lasts `speed` ticks; a tick lasts 2.5 / tempo seconds (the classic tracker rule).
    const double tickSeconds = 2.5 / (mod_->get_current_tempo2() * tempo_);
    const double rowFrames = mod_->get_current_speed() * tickSeconds * sampleRate_;
    const double left = rowFrames - static_cast<double>(framesIntoRow_);
    return left > 0 ? static_cast<std::size_t>(left) : 0;
}

void Deck::onNewRow() {
    lastOrder_ = mod_->get_current_order();
    lastRow_ = mod_->get_current_row();
    framesIntoRow_ = 0;

    if (looping_) {
        ++loopCount_;
        if (loopCount_ >= loopLength_) {
            // Jump back WITHOUT rebuilding the song state, so ringing notes carry on.
            mod_->set_position_order_row(loopOrder_, loopRow_);
            loopCount_ = 0;
            lastOrder_ = loopOrder_;
            lastRow_ = loopRow_;
        }
    }
}

void Deck::resetRowTracking() {
    lastOrder_ = mod_ ? mod_->get_current_order() : 0;
    lastRow_ = mod_ ? mod_->get_current_row() : 0;
    framesIntoRow_ = 0;
}

void Deck::startLoop(int beats) {
    if (!mod_ || beats < 1) {
        return;
    }
    const int intoBeat = row() % kRowsPerBeat;   // how many rows since the beat started
    looping_ = true;
    loopOrder_ = order();
    loopRow_ = row() - intoBeat;                 // snap the start back to the beat
    loopLength_ = beats * kRowsPerBeat;
    loopCount_ = intoBeat;                       // those rows already count as played
}

void Deck::exitLoop() { looping_ = false; }

bool Deck::isLooping() const { return looping_; }

std::string Deck::title() const { return mod_ ? mod_->get_metadata("title") : ""; }
std::string Deck::format() const { return mod_ ? mod_->get_metadata("type_long") : ""; }
int Deck::channels() const { return mod_ ? mod_->get_num_channels() : 0; }
double Deck::durationSeconds() const { return mod_ ? mod_->get_duration_seconds() : 0.0; }
double Deck::positionSeconds() const { return mod_ ? mod_->get_position_seconds() : 0.0; }

void Deck::pressCue() {
    if (isPlaying() || isEnded()) {
        returnToCue();      // playing (or finished): back to the cue, paused
    } else {
        setCue();           // paused: this spot becomes the cue
    }
}
```

### WavWriter.cpp (lost file, lesson version)
```cpp
#include "WavWriter.h"

#include <algorithm>
#include <cmath>

namespace {

// Float sample (-1.0..1.0) to 16-bit integer, clipping anything louder.
std::int16_t floatToInt16(float sample) {
    sample = std::clamp(sample, -1.0f, 1.0f);
    return static_cast<std::int16_t>(std::lround(sample * 32767.0f));
}

} // namespace

WavWriter::WavWriter(const std::string& path, int sampleRate)
    : out_(path, std::ios::binary), sampleRate_(sampleRate) {
    if (out_) {
        writeHeader();   // placeholder: frames_ is still 0
    }
}

WavWriter::~WavWriter() {
    if (out_) {
        out_.seekp(0);
        writeHeader();   // now with the real length
    }
}

bool WavWriter::isOpen() const {
    return static_cast<bool>(out_);
}

std::size_t WavWriter::framesWritten() const {
    return frames_;
}

void WavWriter::write(const float* left, const float* right, std::size_t frames) {
    for (std::size_t i = 0; i < frames; ++i) {
        writeU16(static_cast<std::uint16_t>(floatToInt16(left[i])));
        writeU16(static_cast<std::uint16_t>(floatToInt16(right[i])));
    }
    frames_ += frames;
}

void WavWriter::writeU16(std::uint16_t value) {
    out_.put(static_cast<char>(value & 0xFF));
    out_.put(static_cast<char>((value >> 8) & 0xFF));
}

void WavWriter::writeU32(std::uint32_t value) {
    writeU16(static_cast<std::uint16_t>(value & 0xFFFF));
    writeU16(static_cast<std::uint16_t>((value >> 16) & 0xFFFF));
}

void WavWriter::writeHeader() {
    const std::uint16_t channels = 2;
    const std::uint16_t bitsPerSample = 16;
    const std::uint16_t bytesPerFrame = channels * bitsPerSample / 8;
    const std::uint32_t dataBytes = static_cast<std::uint32_t>(frames_ * bytesPerFrame);

    out_.write("RIFF", 4);
    writeU32(36 + dataBytes);
    out_.write("WAVE", 4);

    out_.write("fmt ", 4);
    writeU32(16);
    writeU16(1);
    writeU16(channels);
    writeU32(sampleRate_);
    writeU32(sampleRate_ * bytesPerFrame);
    writeU16(bytesPerFrame);
    writeU16(bitsPerSample);

    out_.write("data", 4);
    writeU32(dataBytes);
}
```
