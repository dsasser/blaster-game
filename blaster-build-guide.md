# Blaster Build Guide — Decision Log

*Star Wars Trunk-or-Treat 2026 — Blaster subsystem*
*Last updated: August 7, 2026*

## Status

Rev A / MVP scope locked. ProffieOS and Proffieboard are parked for
this year — not required for the trunk game to work. Sound assets
from the parked build are being reused.

## MVP Blaster Spec (Rev A)

Keep the gun itself as simple as possible:

- ESP32 (or small ESP32 board) + trigger button
- 940nm IR LED + NPN/MOSFET driver transistor
- Small battery
- **No onboard speaker, amp, or audio module.** Shot/hit sound
  effects play from the main trunk game controller's existing
  DFPlayer/YX5200 + speaker, not from the gun itself.

This keeps the blaster's job to exactly one thing: send a coded IR
"shot" signal on trigger pull. Matches Phase 1 in the trunk game
guide.

**Next up:** bench-proof step — blaster (trigger + IR LED) firing at
a bare IR receiver, confirm "HIT" prints over serial. This is the
next task to tackle.

## Audio: Reusing the ProffieOS Soundfont

The `blaster/` soundfont folder (originally built for the ProffieOS
DL-44 prop) is being "stolen" for Rev A sound effects.

Checked format on `blast1.wav`, `boot1.wav`, `font.wav`:
- 16-bit PCM, mono, 44.1kHz — clean, portable, no ProffieOS-specific
  quirks.

**Before deploying to the DFPlayer/YX5200:** convert to MP3.
DFPlayer-family clone boards are inconsistent with WAV playback
(skips/glitches); MP3 is close to universally reliable across clone
hardware.

```
ffmpeg -i blast1.wav -codec:a libmp3lame -qscale:a 4 0002.mp3
```

**TODO:** pick which specific sound files the MVP actually needs
(probably just shot-fired + hit-confirmed to start) and
batch-convert/rename for the DFPlayer's numeric file convention.

## Parked: ProffieOS / Proffieboard Blaster Prop

Found already configured in `laser-game/DL-44/ProffieOS/config/
my_blaster.h` — targets a real Proffieboard v3, with motion-sensing,
WS2811 barrel "blade" for muzzle flash, kill/stun/auto mode
switching, ~2% jam chance, unjam-by-clash, 30-shot ammo count. A
legitimate, prop-accurate blaster build — just not this year.

**Why parked:** different hardware stack from the ESP32 already
locked in for the rest of the project (BLE droid, IR targets),
separate toolchain, and ProffieOS has no native concept of "send an
IR code to an external target" — that would need custom code
layered on top regardless.

**If revisited (Rev B / "twin-board" blaster):**
- Run Proffieboard (full prop experience) and a second, IR-only
  ESP32 side by side in the same shell.
- Simplest integration: wire the FIRE trigger switch in parallel to
  both boards — fully decoupled, no firmware coupling needed.
  Tradeoff: IR will fire even on the ~2% of pulls ProffieOS declares
  jammed.
- If jam/ammo-aware IR sync is ever wanted: `Fire()` in
  `props/blaster.h` already funnels through jam/empty checks before
  dispatching to `DoStun()`/`DoKill()`/`DoAutoFire()` — that's the
  hook point (a few lines to toggle a GPIO or send a UART byte).
  Small, surgical edit, not a deep-dive.
- Power: Proffieboard needs its own regulated battery (typically 1S
  LiPo/JST) — separate power domain from the IR-only board unless a
  shared rail is designed.

## Parked: Lightsabers via ProffieOS

Separate future project, unrelated to the trunk game beyond sharing
ProffieOS as a platform. Explicitly not part of this year's MVP
scope.

**Low-cost, zero-build-time action item, if desired:** order a
Proffieboard now, since it's just a hardware lead-time hedge —
doesn't touch build time or MVP scope either way.

## Asset Inventory

- `laser-game/DL-44/blaster/` — soundfont (wav files) kept for
  gun-game reuse. See "Audio" section above for format/conversion
  notes.
- `laser-game/DL-44/DL-44+ANH+Lights+and+Sounds.3mf` — printable
  DL-44 shell. Kept — this is a physical housing model, not
  Proffie-specific firmware.
- **Moved out of this repo:** ProffieOS firmware and
  `ProffieOS_SD_Card` (lightsaber soundfonts) now live at
  `~/Projects/_parked-proffie/`, outside the halloween-2026 project.
  Not deleted, just no longer cluttering the active build — pull
  back in if the lightsaber stretch goal ever gets picked up.
