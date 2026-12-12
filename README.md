# Transparent Water Crystal (`ae_twc.kpf`)

**Author:** Aftonstjarna

Restores the original translucent deep-blue glass look to the remastered Water
Crystal (`obj/txt16/ND-wcrystal.mtl`) while keeping the Remastered Graphics
mesh, specular reflections, and scrolling water shimmer.

## Installation

1. Open your *Thief: The Dark Project Remastered* install folder (`$GAME_DIR`)
   (In Steam: right-click the game → **Manage** → **Browse local files**).
2. Extract `ae_twc-<version>.zip` directly into `$GAME_DIR/` so
   `mods/ae_twc.kpf` goes into `$GAME_DIR/mods/`.
3. Launch the game, open **Extras** → **Mods**, enable **Transparent Water
   Crystal**, make sure it is sorted **above Remastered Graphics**, and click
   **Apply**.

### Alternative: Extract `res/` zip (avoids load-order issues)

The game's default `uber_mod_path` (`./res+kpf:/ubermod`) loads
`$GAME_DIR/res/` at highest priority (above **Remastered Graphics**, Fan
Missions, and `mods/`), requiring no `cam_mod.ini` edits or `-local` launch
flag:

1. Download `ae_twc-<version>-res.zip` and extract it directly into `$GAME_DIR/`
   so `res/obj/txt16/ND-wcrystal.mtl` lands in `$GAME_DIR/res/`.
2. Make sure `ae_twc.kpf` is not also enabled in **Extras** → **Mods** (remove
   it from `$GAME_DIR/mods/` if previously copied there).
3. To uninstall or disable later, delete
   `$GAME_DIR/res/obj/txt16/ND-wcrystal.mtl`.

## What It Changes

Overrides `obj/txt16/ND-wcrystal.mtl` from **Remastered Graphics**:

- Adds `force_full_alpha 1` so the engine renders surfaces behind the crystal
  before drawing it.
- Adds a deep-blue `blend DST_COLOR ZERO` (`RGB 0.35 0.50 0.75`) tint pass over
  the background behind the crystal.
- Blends the remastered diffuse crystal facets semi-transparently
  (`blend SRC_ALPHA INV_SRC_ALPHA`, `alpha 0.45`) and keeps the `env/eng1`
  reflection and scrolling `materials/noise.png` water shimmer passes.

## Changelog

### v1.0.0
- Initial release: restores deep-blue tinted translucency to the remastered
  Water Crystal (`obj/txt16/ND-wcrystal.mtl`) while preserving its reflections
  and water shimmer.

## AI Notice

This mod and its documentation were created with AI assistance; the maintainer
reviews and playtests all output.
