# Snapmaker U1 presets for Snapmaker Orca

Process (print quality) and filament presets for the **Snapmaker U1 with 0.4 mm nozzles**, tuned on top of
Snapmaker's own U1 presets. They were made with Snapmaker Orca 2.4.1, and each one inherits from a built-in Snapmaker
preset, so they need a Snapmaker Orca version that has the U1 profiles.

## Install

1. Close Snapmaker Orca. It rewrites its preset files when it exits.
2. Copy the `default` folder from this repository into Snapmaker Orca's `user` folder, and let your file manager merge
   and replace:
   - Windows: `%APPDATA%\Snapmaker_Orca\user\`
   - macOS: `~/Library/Application Support/Snapmaker_Orca/user/`
   - Linux: `~/.config/Snapmaker_Orca/user/`
3. Start Snapmaker Orca. The presets appear under "User presets" when the Snapmaker U1 (0.4 nozzle) printer is selected.

Merging only adds or replaces files with the same names; your other presets stay. A preset of yours with exactly
the same name as one of these will be overwritten, so back up the `user` folder first if you are unsure.

If you are signed in to a Snapmaker account, your presets may live in `user/<account id>` instead of `user/default`.
In that case copy the `process` and `filament` folders into that account folder.

## Process presets

| Preset | Use | What differs from Snapmaker's preset |
|---|---|---|
| 0.20mm Standard (optimized) | Everyday, fastest | Arachne walls, adaptive cubic infill 10 %, 0.8 mm top shell, scarf seams (2 walls like Snapmaker's; use Balanced / High Quality for 3 walls) |
| 0.20mm Balanced (optimized) | Visible surfaces, faster than HQ | Based on High Quality; outer wall 120 mm/s @ 3000 mm/s², inner wall 200 mm/s @ 5000 |
| 0.20mm High Quality (optimized) | Best 0.20 mm surface | 3 walls, aligned seam with scarf, default acceleration 8000 (walls and top keep their own) |
| 0.16mm Standard (optimized) | Finer layers | Arachne, adaptive cubic 10 %, infill combination, scarf seams |
| 0.12mm Standard (optimized) | Fine detail | As 0.16, plus outer wall 90 mm/s |
| 0.10mm Standard (optimized) | Fine detail | Like 0.12 with 0.10 mm layers (first layer stays 0.20) |
| 0.08mm Standard (optimized) | Very fine detail | As 0.12, outer wall 90 mm/s |
| 0.10mm Color Mixing (optimized) | Snapmaker's colour mixing mode | Same base changes as 0.12 |
| 0.12 / 0.10 / 0.08mm Small parts (low stringing) | Tiny, detailed parts (minis, small guns) | Like Standard, but outer wall 60 / inner wall 120 mm/s, acceleration 5000, no travel detours, fewer infill retractions. Use with a "small parts" filament preset |
| 0.20 / 0.16mm TPU low stringing | TPU 95A | 2 walls, gyroid 15 %, lower accelerations, no travel detours |

All of them also use a 25 mm prime tower with a 3 mm brim and 15 mm³ prime volume, a 0.6 mm bottom shell, and wipe
on loops. Supports are off by default (Snapmaker's default); switch them on per model when it needs them.

## Filament presets

| Preset | Based on | Settings |
|---|---|---|
| Elegoo Rapid PLA+ @U1 | Generic PLA High Speed | 225 °C, max flow 21 mm³/s |
| SUNLU High Speed Matte PLA @U1 | Generic PLA High Speed | 220 °C, bed 60 °C, max flow 18 mm³/s |
| Elegoo Rapid PLA+ small parts @U1 / SUNLU High Speed Matte PLA small parts @U1 | as above | Less stringing on tiny parts: nozzle 10 °C cooler (first layer unchanged), retraction 40 mm/s from 0.5 mm travel, z-hop 0.2 mm, at least 8 s per layer |
| TPU 95A @U1 | Generic TPU | 225 °C, bed 45 °C, max flow 3.5 mm³/s |
| TPU 95A low stringing @U1 | Generic TPU | 225 °C, bed 45 °C, max flow 3 mm³/s, wipe, slower retraction |

**The max flow values limit print speed more than anything else, and they depend on the spool and the printer.**
The Elegoo value comes from Orca's max volumetric speed test on one U1 (defects from 26 mm³/s, set to 21). The SUNLU
value is an estimate that has not been tested yet. Run the test yourself (Calibration > Max flowrate, for example
8 to 30 mm³/s in steps of 0.5) and set your own value under the filament's "Max volumetric speed".

## Notes

- Presets inherit from Snapmaker's built-in presets, so Snapmaker Orca updates to those still reach you.
- Only use these presets with 0.4 mm nozzles.
