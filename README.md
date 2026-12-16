# Kingdom Rush Frontiers — PS Vita Port

<p align="center"><img src="extras/livearea/bg.png" width="560"></p>

Unofficial native PS Vita port of **Kingdom Rush Frontiers** (Android version **6.4.18**, Ironhide Game Studio).

Kingdom Rush Frontiers on Android runs on the LÖVE 0.10.2 engine with LuaJIT. This project builds LÖVE 0.10.2
natively for the PS Vita (SDL2 + vitaGL) and runs the game's original, unmodified scripts and assets
taken from your own copy of the game. No game files are included.

## Status

**Playable.** Tested on a physical PS Vita: menus, the world map, shop, heroes, encyclopedia and levels
work with touch controls. The game follows the Vita system language (English, French, Spanish, German,
Portuguese, Russian, Japanese, Korean, Chinese; other languages fall back to English).

| Feature | Status |
| --- | --- |
| Menus, map, shop, heroes, encyclopedia | ✅ |
| Levels / gameplay | ✅ |
| Touch controls | ✅ |
| Music and sound | ✅ |
| Saves | ✅ `ux0:data/KingdomRushFrontiers/save` |
| Shader effects (glow, outline, tint) | ✅ |
| Google services (sign-in, cloud, purchases, ads) | ❌ not available |

## Requirements

- PS Vita with HENkaku / h-encore / Enso and VitaShell
- `ur0:data/libshacccg.suprx` (install and run ShaRKF00D from VitaDB once)
- Your own copy of **Kingdom Rush Frontiers 6.4.18** for Android: the split files `kr2_gc32.apk`
  and `kr2_assets.apk` (or an `.xapk` that contains them)

  When the game is installed from Google Play these files are on the phone as
  `split_kr2_gc32.apk` and `split_kr2_assets.apk`. They can be copied to a PC with `adb`
  (USB debugging on), no root needed:
  ```
  adb shell pm path com.ironhidegames.android.kingdomrushfrontiers
  adb pull <path of split_kr2_gc32.apk>
  adb pull <path of split_kr2_assets.apk>
  ```
- Python 3 on a PC (for the extractor)
- About 210 MB free on `ux0:`

## Installation

1. Extract the game data on a PC:
   ```
   python kr_extract.py kr2_gc32.apk kr2_assets.apk
   ```
   (the `split_` file names work too).
   This creates a `KingdomRushFrontiers` folder.

   Manual alternative (any zip tool, the `.xapk` and `.apk` files are zip archives):
   - `kr2_gc32.apk`: contents of `assets/gc32/` → `KingdomRushFrontiers/game/lovegame/`
   - `kr2_assets.apk`: `assets/kr2-phone` and `assets/all-phone` → `KingdomRushFrontiers/game/lovegame/_assets/`
2. Copy the `KingdomRushFrontiers` folder to `ux0:data/`. This file must exist:
   ```
   ux0:data/KingdomRushFrontiers/game/lovegame/main.lua
   ```
3. Install `KingdomRushFrontiers.vpk` with VitaShell and start the game from LiveArea.

If the game shows "game data not found", the files are not in the right place.

```
ux0:data/KingdomRushFrontiers/
├── game/lovegame/        game data from your APK (main.lua, all/, kr2/, lib/, _assets/...)
├── save/                 save games (created by the game)
└── stdout.txt            log
```

## Known Issues

- The text effects (outline, glow, colour bands, soft edge) use Vita versions of the game's shaders with a
  fixed sampling grid, so they can look slightly different from the phone version.
- Big textures are compressed to DXT5 when loaded so they fit into Vita memory (small quality loss).
- The first start and level loading take a few seconds longer than on a phone.

## How it works

- `vendor/love` — LÖVE 0.10.2 with PS Vita changes (all marked with `LOVE_VITA`): paths, touch input,
  thread stack sizes, PNG decoding with libpng, DXT5 texture upload, freeing decoded images after upload.
- `source/vita_alloc.c` — every allocation of 1 MB or more gets its own kernel memory block, so loading
  many levels in a row cannot fragment the heap (vitaGL is built with `HAVE_WRAPPED_ALLOCATORS=1` so its
  GPU buffers stay in the GPU-mapped heap).
- `source/` — Vita glue: SDL2 ↔ vitaGL context, touch reader, heap/clock setup, small libc stubs.
- `overlay/` — packed into the VPK and mounted on top of the game files: switches off Android-only
  platform services and replaces the Android JNI bridge with a stub that reports the Vita system
  language. It also holds Vita versions of the text effect shaders (`_assets/all-phone/shaders`):
  the originals size their sampling loops from uniforms, which the Vita shader compiler cannot build,
  and one failed compile leaves the compiler unusable for every later shader. The game files stay
  untouched.
- `nodata/` — screen shown when the game data is missing.
- `tools/kr_extract.py` — copies the needed files out of the APK/XAPK.

## Building from Source

Requirements: [VitaSDK](https://vitasdk.org) (with SDL2, LuaJIT, OpenAL, PhysFS, FreeType, libpng,
libvorbis/ogg/theora, mpg123, modplug packages), CMake 3.5+, Python 3.

```
git clone --recursive https://github.com/Przemek031/kingdomrush-frontiers-vita
cd kingdomrushfrontiers-vita
cmake -S . -B build
cmake --build build -j8
```

vitaGL is built automatically from the submodule (with `HAVE_GC_ON_FINISH=1`). The result is
`build/kingdomrushfrontiers.vpk`.

## Disclaimer

Kingdom Rush Frontiers is a trademark of Ironhide Game Studio. This project is not affiliated with or endorsed by
Ironhide. No game assets or code are distributed here; you must own the game.

## Credits

- Ironhide Game Studio — Kingdom Rush Frontiers
- LÖVE developers — LÖVE 0.10.2
- Rinnegatamante — vitaGL
- VitaSDK team and contributors
- TheFloW and the Vita homebrew scene

## License

Port code (`source/`, `overlay/`, `nodata/`, `tools/`): MIT, see [LICENSE](LICENSE).

Third-party components:

| Component | License | Notes |
| --- | --- | --- |
| LÖVE 0.10.2 (`vendor/love`) | zlib | Modified for PS Vita; every change is marked `LOVE_VITA` |
| vitaGL (`vendor/vitaGL`, submodule) | LGPL-3.0 | Unmodified, built from source |
| OpenAL Soft, mpg123 (VitaSDK) | LGPL-2.1 | Statically linked; the full source and build system of this port are published here, so the VPK can be rebuilt and relinked against modified versions of these libraries |
| SDL2, PhysicsFS, zlib | zlib | |
| LuaJIT | MIT | |
| FreeType | FreeType License | Portions of this software are copyright © The FreeType Project (www.freetype.org). All rights reserved. |
| libpng, libogg, libvorbis, libtheora, libmodplug | libpng / BSD / public domain | |
