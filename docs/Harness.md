# Harness

> Developer notes (written in [sfm-modkit](https://github.com/FlanderDev-NSFW), where the mod is developed with
> an in-game test bridge; paths like `./tools/dev.ps1` and `docs/knowledge/` refer to that kit): how it works, settings and
> diagnostics. The player readme (shipped in the release zip) is [`README.md`](../README.md).

A wearable harness for SecretFlasherManaka (BepInEx 6 IL2CPP): belt, thigh hoops and two pistons driven by crossed cords.
Single-player/offline only.

**Needs RestraintHub** (2.0.0+, a separate download): the panel row, the worn list, F routing and missions are the hub's. Holds
no body part and blocks nothing, so it can be worn with any other restraint.

**Status 2.0.0:** first release (2.x like the other restraint mods for RestraintHub 2).

## How it works
- **Model:** `src/Harness/assets/harness.hrn` (embedded), the mod's own format (`Logic/HarnessFile.cs`), exported from the model's
  Blender source. Credit and licence: `LICENSE-MODELS`.
- **Fit (`HarnessRig.cs`):** placed by body landmarks from a bake of her body: the belt and the thigh hoops shaped to her outline,
  the guides on the game's pelvis anchors, pistons and guides with their own size (`Fit.PelvisSize`) and a clearance report.
- **Drive:** each piston's stroke follows its cord's length between the thigh hoops - they move as she moves her legs.
- **Lock:** SfmKit's `LockMachine` (`Unlock.*`); the worn state is saved in the slot (`Harness.Locked`) through the hub's
  `OnSave` / `OnLoad`.

## Config (`BepInEx/config/FlanderDev.SFM.Harness.cfg`)
| Key | Default | Meaning |
|---|---|---|
| Unlock.AttemptSeconds | 4.5 | seconds of holding F per attempt |
| Unlock.SuccessChance | 1 | chance that an attempt frees her |
| Fit.Size | 0.78 | hardware and straps against her body |
| Fit.BeltHeight | 0.55 | belt from hip joints (0) to chest (1) |
| Fit.HoopAlongThigh | 0.6 | hoops from hip (0) to knee (1) |
| Fit.PelvisSize | 0.6 | pistons and guides against the rest |
| Fit.FrontSeat | 0 | front guide out (+) / in (-), mm |
| Fit.GuideDrop | 0.03 | guide band centre below its anchor (model metres) |
| Fit.ScaleTrim | 1 | multiplies the model's size |

## Diagnostics (bridge, session started with `--allow-invoke`)
`game call Harness.HarnessController PutOnNow`, `MeasureNow`, `Stroke <0..1>` (forces the stroke), `game get
Harness.HarnessController::Status` (size, strokes, cord lengths). Log markers: `[SFM-ACCEPT] load:`, `parts:`.

## Verification
- L3 2.0.0 port (2026-11-07, RestraintHub 2.0.0): listed in the hub's panel (`U`, Wearables) next to the other wearables.
- Earlier fit work (2026-11-06): see the commit history.
- L3 3.0.0 (2026-11-28, FMF 0.1.0 with RestraintHub 2.5.0; second copy): needs RestraintHub `^2.5.0` - the hub FMF ships - so the major version; the README points to FMF's screen (U: Restraints / Placed tab) instead of the retired panel, the requirement is FMF, the config's `RingLabel` text names FMF's tab; CI takes the hub from FMF's release (`build/ci.py deps`). Built and tests green; deployed with the other eight restraint mods: "Loading [Harness 3.0.0]", registered, on the Restraints tab ("Ready to equip"). Negative control: with the standalone RestraintHub 2.3.2 instead of FMF, BepInEx refused it: "missing dependencies: FlanderDev.SFM.RestraintHub (^2.5.0)". Rechecked through FMF the same day: equipped / placed from FMF's tabs, its setting, the key lock (not for placeables), struggling free, and with RtHub_* missions and a save / load - see FMF's `docs/FMF.md` "E.1".

## Next
- Influence the ecstasy gauge like the game's piston machine (planned; `docs/knowledge/api-notes/player-stats.md`).

## Links (RestraintHub 2.7, 2026-12-19, L3)
`Wearable.Connectors` (in `Plugin.cs`): the front ring, both side D-rings and the back strap - FMF's links hook there while it is worn. Each point is a part of the model (or her
bone), found by path once and again after a rebuild; positions measured on her through FMF (`LinkDebug.Parts`). Checked in FMF's
dev copy: the points listed while worn and gone when taken off (FMF unhooks a link whose end is gone after 1 s).
