# Changes since the baseline commit

This fork is based on commit [`bbdb3ac5af2774c92b85c4d9b2a238f606911e66`](https://github.com/viewizard/astromenace/commit/bbdb3ac5af2774c92b85c4d9b2a238f606911e66), which was the latest commit when the fork was created. The game version string remains 1.4.3. This document covers changes made after that baseline.

## Fullscreen display handling

- Fullscreen mode supports displays wider than 16:9. It uses the display's full height for the game view, keeps the supported scene at 16:9, and centers it with black bars on the sides. Wider displays therefore do not expose additional horizontal scene area.
- Display mode dimensions are preferred when detecting the desktop resolution, with display bounds used as a fallback. This helps avoid using DPI-scaled bounds as the physical display resolution on Windows.
- OpenGL viewport setup, 2D menu rendering, mouse coordinate conversion, and mouse warping account for the letterbox offset and for differences between SDL window and drawable sizes. These adjustments are intended to keep interface elements and mouse input aligned on high-DPI displays.
- Available fullscreen modes are no longer limited to 16:9; the existing lower aspect-ratio limit remains.

These changes affect fullscreen rendering and input. **High-resolution or max-height windowed modes are not included.**

## Changed source files

- `src/platform/video.cpp` — allows fullscreen modes wider than 16:9 and prefers desktop display-mode dimensions, falling back to display bounds.
- `src/core/graphics/gl_main.cpp` — adds the centered 16:9 letterbox viewport for wider fullscreen displays and uses drawable dimensions when setting viewports.
- `src/core/graphics/gl_draw2d.cpp` — adjusts the 2D projection for the letterbox offset so menus remain aligned with the game viewport.
- `src/core/graphics/graphics.h` — declares the function used to retrieve the letterbox viewport.
- `src/core/platform/mouse.cpp` — converts mouse coordinates between SDL window and drawable sizes, including viewport offsets and DPI scaling.
- `src/game/game.cpp` and `src/menu/menu.cpp` — scale mouse warping when centering the pointer for gameplay and menus.

## Build and documentation changes

- Added `CMakePresets.json` with Windows Debug and Release presets for MSYS2 UCRT64 MinGW, Ninja, and the project's prebuilt 64-bit dependencies. The preset paths assume MSYS2 is installed at `C:/msys64`; adjust them for other setups.
- Added `.vs` and the prebuilt MinGW dependency folders to `.gitignore`.
- Revised `README.md` with this fork's fullscreen behavior and Windows build instructions.

No gameplay content or mission behavior was intentionally changed.
