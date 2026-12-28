# Weapon Model Menu Guide (First Implementation)

This document explains the first implementation added to the client so you can learn and add new models manually.

## What was implemented

- Limbo menu now shows model options for Rifle, SMG, and Shotgun.
- Each weapon has 4 model slots (Model 1..4).
- SMG Model 2 is wired to your custom folder:
  - `Models/Weapons/SMG_RGB_m4_magpull`
- Press `L` in game to open limbo and choose team, weapon type, and model variant.

## Important behavior

- Weapon type still follows game protocol (`Rifle`, `SMG`, `Shotgun`).
- Model variant is client-side cosmetic state.
- This first implementation wires model variants to SMG skin scripts.
- Rifle/Shotgun model variant menu entries are ready in UI, but skin script wiring is not added yet.

## Files changed and why

1. `Sources/Client/LimboView.h`
- Added menu item enum entries for model rows.
- Added weapon model selection state and getter/setter methods.

2. `Sources/Client/LimboView.cpp`
- Added UI rows:
  - Rifle + 4 model rows
  - SMG + 4 model rows
  - Shotgun + 4 model rows
- Added click/key handling for model selection.
- Added model selection persistence in limbo state.

3. `Sources/Client/Client.h`
- Added `selectedWeaponModels` array in `Client` state.
- Added methods to get/set selected model by weapon type.

4. `Sources/Client/Client.cpp`
- Added helper mapping from `WeaponType` to model index.
- Syncs model selection from limbo when spawn is pressed.
- Restores model selection into limbo on world setup.

5. `Sources/Client/Client_Input.cpp`
- When `L` opens limbo, current selected model variants are copied into limbo UI.

6. `Sources/Client/ClientPlayer.h`
- Added overloaded script factory method with `int modelVariant` argument.

7. `Sources/Client/ClientPlayer.cpp`
- SMG script factories now take `(Renderer, AudioDevice, int)`.
- For local player, selected SMG model variant is passed into scripts.

8. `Resources/Scripts/Skin/SMG/ThirdPerson.as`
- Added `modelVariant` support.
- Variant mapping:
  - Model 1 -> `Models/Weapons/SMG/Weapon.kv6`
  - Model 2 -> `Models/Weapons/SMG_RGB_m4_magpull/Weapon.kv6`
  - Model 3/4 -> default path (fallback)

9. `Resources/Scripts/Skin/SMG/View.as`
- Added `modelVariant` support in first-person skin.
- Variant mapping:
  - Gun:
    - Model 1 -> `Models/Weapons/SMG/WeaponNoMagazine.kv6`
    - Model 2 -> `Models/Weapons/SMG_RGB_m4_magpull/WeaponNoMagazine.kv6`
  - Magazine:
    - Model 1 -> `Models/Weapons/SMG/Magazine.kv6`
    - Model 2 -> `Models/Weapons/SMG_RGB_m4_magpull/Magazine.kv6`
  - Model 3/4 -> default path (fallback)

## Required files for your custom SMG (Model 2)

Your custom folder should contain at least:

- `~/.local/share/sopaspades/Resources/Models/Weapons/SMG_RGB_m4_magpull/Weapon.kv6`
- `~/.local/share/sopaspades/Resources/Models/Weapons/SMG_RGB_m4_magpull/WeaponNoMagazine.kv6`
- `~/.local/share/sopaspades/Resources/Models/Weapons/SMG_RGB_m4_magpull/Magazine.kv6`

If `WeaponNoMagazine.kv6` or `Magazine.kv6` is missing, first-person SMG model loading may fail for Model 2.

## Build and test

```bash
cd ~/sopaspades/sopaspades.mk
make -j$(nproc)
./bin/sopaspades
```

Test flow:

1. Join server.
2. Press `L` to open limbo.
3. Choose `SMG`.
4. Choose `Model 2: SMG_RGB_m4_magpull`.
5. Spawn.

## How to add another SMG model manually

Example: add Model 3 with folder `SMG_XYZ`.

1. Put files in:
- `Resources/Models/Weapons/SMG_XYZ/Weapon.kv6`
- `Resources/Models/Weapons/SMG_XYZ/WeaponNoMagazine.kv6`
- `Resources/Models/Weapons/SMG_XYZ/Magazine.kv6`

2. Edit `Resources/Scripts/Skin/SMG/ThirdPerson.as`
- In `ResolveWeaponModelPath()`, change:
```as
case 2: return "Models/Weapons/SMG_XYZ/Weapon.kv6";
```

3. Edit `Resources/Scripts/Skin/SMG/View.as`
- In `ResolveGunModelPath()`, change:
```as
case 2: return "Models/Weapons/SMG_XYZ/WeaponNoMagazine.kv6";
```
- In `ResolveMagazineModelPath()`, change:
```as
case 2: return "Models/Weapons/SMG_XYZ/Magazine.kv6";
```

4. Rebuild and test.

## How to wire Rifle and Shotgun variants (next step)

You need to do the same script-side variant pattern for:

- `Resources/Scripts/Skin/Rifle/ThirdPerson.as`
- `Resources/Scripts/Skin/Rifle/View.as`
- `Resources/Scripts/Skin/Shotgun/ThirdPerson.as`
- `Resources/Scripts/Skin/Shotgun/View.as`

Then update `ClientPlayer.cpp` factory signatures and argument passing exactly as done for SMG.

## Notes

- This implementation is intentionally direct and explicit so it is easy to learn.
- You can refactor later into shared helper functions or config-driven model registration.
