# SDR Knob Vibe Developer Kit 1.0

Give this folder to your AI coding assistant and make the controller your own.
The kit contains the editable ESP32 UI, Windows companion, SDR# controller plugin,
regression tests, an adapter template, and build/install/backup scripts. It is a
source kit; development tools and third-party firmware dependencies are obtained
on the recipient's machine. No complete SDR program or private device backup is included.

## Start with your assistant

1. Extract the ZIP to a writable folder on a Windows PC. Keep the directory structure.
2. Open that folder in your AI coding tool, or attach the source/documents to an
   assistant that can return code. Copy `AI-STARTER-PROMPT.txt` into the conversation.
3. Copy `MY-SETUP.md` to `MY-SETUP.local.md` and fill in the local copy together. Identify exact board model, SDR versions/paths,
   desired controls, USB orientation, and one program to test first.
4. Copy `kit.example.json` to `kit.local.json` and enter your SDR# executable path
   if using SDR#. This is a build configuration; listing a program does not implement an adapter.
5. Follow `docs/BUILD-AND-RECOVERY.md`. Start with source tests, then one receiver,
   then the device. Change only your local copy; save a known working version.

Your assistant should read `AGENTS.md`, `docs/ARCHITECTURE.md`, and the support
matrix before changing code. `AGENTS.md` is ordinary text for any coding assistant;
automatic loading depends on the tool. A chat-only assistant will need you to run
commands and return the results.

## What currently works

The baseline is SDR Knob 0.2.0, developed for the **Waveshare
ESP32-S3-Knob-Touch-LCD-1.8-EN**, with 16 MB flash, 8 MB PSRAM and Windows x64.
Confirm the exact board before building or flashing; other boards need a hardware port.

The main screen has Tune, Volume, Review, Mute and Learn. Review keeps Tune and
Volume and adds Play, Pause and Back. Tune follows SDR#'s selected tuning step.
Learn uses SDR# 1922's AGC Learn button action. Review starts with 3-second rotary seeks.
The baseline display and touch are rotated 180 degrees; choose 0 or 180 at build time.

| Integration | Included status |
| --- | --- |
| SDR# 1922 | Working baseline, compiled against two 1922 builds; tuning, gain, mute, Learn and playback commands tested |
| IQ Review / Live Rewind | Controller interface documented; compatible playback add-ons must already be present or be implemented separately |
| Jaguar | Unfinished source reference in `desktop.py`, disabled; requires further integration and testing |
| SDR Console, WavViewDX, KiwiSDR | Adaptation plans and a template; no working adapters supplied |

The latest 0.2 screen changes passed desktop tests and device boot checks. The
original project's final physical touch/rotary confirmation of that screen revision
was not recorded. Each recipient must do their own end-to-end check.

## Folder map

- `src/companion`: Python routing, USB and Windows UI; `app.py` is the entry point.
- `src/sdrsharp`: C# controller, AGC Learn and playback bridge.
- `src/firmware`: original controller sketch and LVGL configuration.
- `src/tests`: baseline routing/protocol tests, independent of the device.
- `examples/adapter_template.py`: executable adapter contract with a fake backend in tests.
- `tools`: local setup/build, controller install/rollback, firmware preparation.
- `docs`: protocol, architecture, receiver integration, testing, sources and scope.

Vendor driver/LVGL files are fetched from a hash-pinned manufacturer archive and
prepared under `build/`. Their source is not relabeled as project-owned code.
The Airspy-specific playback add-on projects are not bundled. Read
`docs/SDRSHARP-PLAYBACK.md` and `LICENSE-SCOPE.md` for the boundary.

Private settings, paths, recordings, device identifiers and backups belong in your
local files. `tools/Make-Share-Zip.py` uses an allowlist to share the kit without
those files. Do not share your entire development directory after using it.
