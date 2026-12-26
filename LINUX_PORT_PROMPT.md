# BGS - Better Gun Sounds — Linux / PengVIn Porting Guide

This repository is a fork of `Kepyyy/BGS-Better-Gun-Sounds` (MIT license; audio assets CC0) created to port the mod to native Linux (`.so`) for **GTA VI (Xbox Series 1.0.2.1)** running under **PengVIn** with **VISE (`libvise_core.so`)** on Fedora Linux.

Keep the port cross-platform (`#ifdef _WIN32` / `#else`) so Windows builds stay intact.

---

## Step 1: Inspect the Local Fedora / PengVIn / VISE Setup First (Before Editing Code)

1. Locate (or ask the user for) the local **PengVIn** and **VISE** directories (`libvise_core.so`, `plugins/`, and any VISE SDK headers/repo).
2. Check installed toolchain & audio dependencies:
   - `g++` or `clang++` (C++20 + AVX2/FMA support)
   - Available audio stack / headers (PipeWire, PulseAudio, ALSA, SDL3)
3. **Critical VISE checks** against the installed `libvise_core.so` (or VISE headers/docs):
   - Confirm it exposes **VISE ABI ≥ 1.6** and actually implements `ViseHost::hook` (`register_hook`) on Linux/PengVIn. (BGS hooks `0x4A7680` to mute vanilla gunshots and intentionally disables itself if `g_hook == 0`.)
   - Confirm whether `libvise_core.so` advertises `"pause_menu"`, `"overlay_draw"`, and `"keyboard"` capabilities on Linux, and what keycode format `onKey` passes (Windows `VK_*` codes vs Linux/X11/SDL codes).
   - Confirm that `ViseHost` callbacks use System V AMD64 ABI (native Linux ELF) while game functions / hook detours invoked from the mapped PE64 game image use Microsoft x64 ABI (`ms_abi`).
4. Summarize what you found before making code changes.

---

## Step 2: Technical Porting Plan

The entire acoustic / ray-tracing DSP engine (`src/engine/*`) is **already 100% platform-independent C++20 + `<immintrin.h>`**, and `src/vise.h` **already implements the VISE C ABI** (`vise_plugin_init` / `vise_plugin_shutdown`). All platform-specific code lives in `src/*.h` and `src/main.cpp`.

### 1. Calling Convention (`__attribute__((ms_abi))`) — CRITICAL
PengVIn executes the Win64/Xbox PE `1.0.2.1` binary natively on Linux, so **every direct call into game RVAs and the hook detour called by the game** must use Microsoft x64 ABI on Linux (`#ifdef _WIN32 #define BGS_MS_ABI #else #define BGS_MS_ABI __attribute__((ms_abi)) #endif`), while `vise_plugin_init`, `vise_plugin_shutdown`, and `ViseHost` callbacks stay on native SysV ABI:
- `src/mute.h`:
  - `PlayFn` (`g_play`, line 17)
  - `FindFn` (`g_find` at `0x4DD3550`, line 19)
  - `playSound` detour (line 147, called by the game at `0x4A7680`)
- `src/game_peds.h`:
  - Direct call to `(g_base + kEntityId)` (`0x2A6520`, line 29)
- `src/game_rays.h`:
  - All 4 function pointers in `struct Direct` (`take`, `name`, `lock`, `unlock`, lines 10–15) and their casts in `openReader()` (`0x1ABA2A0`, `0x4FC21D0`, `0x4B40`, `0x4D9DAB0`, lines 34–35)

### 2. Audio Output (`src/audio_output.h`)
- Keep `Mixer` and `mixInto(float* out, int frames)` (48 kHz stereo float32, lines 81–158) unchanged.
- Replace only the ~70-line WASAPI/COM/AVRT backend (`playDevice()` / `audioThread()`, lines 160–231) on Linux:
  - Recommended: single-header **miniaudio** (`miniaudio.h`, auto-uses PipeWire/PulseAudio/ALSA via `dlopen` with zero extra runtime library dependencies) or native PipeWire / `libpulse-simple`.
  - **PengVIn caveat**: PengVIn runs `unshare(CLONE_NEWUSER | CLONE_NEWNET)` at startup. Do **not** spawn threads inside a shared-library constructor (keep spawning worker/watch/audio threads inside `run()`, after `vise_plugin_init`, as BGS already does). Use standard filesystem-path Unix sockets (PipeWire/PulseAudio default), not abstract sockets.
  - Keep `_mm_setcsr(_mm_getcsr() | 0x8040)` via `<immintrin.h>`.

### 3. MSVC SEH (`__try` / `__except`) → POSIX Signal Guard
Replace MSVC SEH used to tolerate concurrent game memory mutations in:
- `src/mute.h`: `slotName()` (lines 22–40)
- `src/game_bullets.h`: `rounds()` (lines 28–42)
- `src/game_peds.h`: `pedId()` (lines 27–32), `poolNow()` (lines 39–45), `slotAt()` (lines 50–54)

Implement a small thread-local `sigsetjmp` / `siglongjmp` guard with `sigaction` (`SIGSEGV`, `SIGBUS`) that **chains to any previously installed signal handler** when our thread-local guard is inactive (essential because `libvise_core.so` installs its own signal guard).

### 4. Lifecycle, Win32 Types, Paths, Timers & File I/O
- `src/vicehook.h` & `src/vise.h`:
  - Guard `<windows.h>` and `openViceHook()` / `GetModuleHandleW` / `GetProcAddress` with `#ifdef _WIN32`.
  - Provide portable typedefs/types for `HMODULE` (`void*`), `DWORD` (`uint32_t`), `BOOL` (`int`) on Linux so `vise.h` and shared code compile cleanly.
  - Keep the `static_assert` ABI layout checks in `src/vise.h` (lines 84–87) active and verify they pass on Linux x86-64.
- `src/mod.h`:
  - `BGS_NAME`: UTF-8 `"BGS - Better Gun Sounds"` on Linux (keep `L"..."` on Windows, or unify via `std::filesystem::path`).
  - `now()`: `std::chrono::steady_clock` on Linux instead of `QueryPerformanceCounter`.
- `src/settings.h`:
  - `iniPath()`: UTF-8 path on Linux.
  - `writeFile()`: `std::filesystem::rename` (atomic on POSIX) and `std::filesystem::remove` instead of `MoveFileExW` / `DeleteFileW`.
- `src/main.cpp`, `src/mute.h`, `src/audio_output.h`, `src/shot_jobs.h`:
  - `Sleep(ms)` → `std::this_thread::sleep_for(std::chrono::milliseconds(ms))`; `Sleep(0)` → `std::this_thread::yield()`.
  - `<intrin.h>` → `<immintrin.h>` for `_mm_getcsr` / `_mm_setcsr`.
- `src/main.cpp` entry point & exports:
  - Guard `DllMain` with `#ifdef _WIN32`.
  - Export `vise_plugin_init`, `vise_plugin_shutdown`, and `mixForTest` with `__attribute__((visibility("default")))` on Linux.
  - Inside `vise_plugin_init` on Linux: resolve `g_dir` via `dladdr((void*)&vise_plugin_init, &dlInfo)` (with the same `.vise-hot` parent-directory check), open optional `BGS - Better Gun Sounds.log` via `fopen(..., "w")` if it exists, start `now()`, and skip the Windows `GetModuleHandleExW` ViceHook-bridge check.

### 5. Input & In-Game Pause Menu (`src/main.cpp`, `src/menu.h`)
- `src/main.cpp` (`Game::key()`, lines 333–342): Replace `GetForegroundWindow` / `GetAsyncKeyState(VK_END)` on Linux with a flag toggled via VISE's `onKey` callback (matching the keycode format confirmed in Step 1).
- `src/menu.h`:
  - Guard `<xinput.h>` and `heldButtons()` (lines 141–172) for `_WIN32`; stub `heldButtons()` to return `0` on Linux initially (or wire up SDL/evdev/VISE gamepad input if available).
  - Verify key constants in `onKey` (`VK_ESCAPE`, `VK_BACK`, `VK_UP`/`DOWN`/`LEFT`/`RIGHT`, `VK_PRIOR`/`NEXT`, `VK_DELETE`) match what `libvise_core.so` delivers on Linux.
  - Keep all `ViseDraw` / `pauseEntry` / `onDraw` UI code intact (it is already OS-agnostic).

---

## Step 3: Build Script & Verification

1. Add a `build.sh` that compiles `src/main.cpp` with:
   ```bash
   g++ -std=c++20 -O2 -mavx2 -mfma -shared -fPIC -fvisibility=hidden \
       src/main.cpp -o "build/BGS - Better Gun Sounds.so" -lpthread -ldl -lm
   ```
   (plus any audio backend flags if not using `dlopen`/miniaudio), and copies `BGS - Better Gun Sounds.ini` and `sounds/` into `build/BGS - Better Gun Sounds/sounds/`.
2. Verify the `.so`:
   - `nm -D "build/BGS - Better Gun Sounds.so"` shows `vise_plugin_init` and `vise_plugin_shutdown` exported.
   - `ldd "build/BGS - Better Gun Sounds.so"` has no unexpected/missing shared library dependencies.
3. Help install the build output into VISE's `plugins/` directory with an empty `BGS - Better Gun Sounds.log` file next to the `.so`, then check the log after launching GTA VI under PengVIn for:
   - `READY`, `WEAPONS`, `PEDS`, `BULLETS`, `RAYS`, `MUTE ok`, `AUDIO opened`, and `PAGE`.
