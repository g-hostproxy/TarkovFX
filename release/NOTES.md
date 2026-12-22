## TarkovFX v1.4.0

**Download `TarkovFX-v1.4-win64.zip`, unzip it, and run `TarkovFX.exe`.** First time? Open the **Setup** tab and get every item green.

### Fixed
- **Gunshots getting louder and louder in rapid fire (G28, full-auto).** The old compressor let the first crack through, then let go before each shot's echo had died, and make-up gain boosted the echoes so they piled up. All factory presets now use calmer compressor timing (10 ms attack, 300 ms release, no auto release), plus the new blast suppression below.

### New
- **Blast suppression:** a second ReaComp used as a look-ahead limiter in front of the main compressor. It sees each shot 3 ms before it lands, clamps it at 20:1 and holds for 250 ms through the echo. Low / Med / High buttons on the Compressor tab, plus Clamp level, Hold and Look-ahead sliders.
- **StepSense:** a footstep-boost slider on the Equalizer tab. It lifts 2–6 kHz and trims the bass on top of your EQ (0–100%).
- **IEM presets:** *IEM StepSense* (slot 3) and *IEM Blast Guard* (slot 4), tuned for in-ear monitors: harder bass cut, gentler footstep lift, and the 8–10 kHz hiss peak tamed.
- **TarkovFX Pro** (still locked) retuned with blast suppression.

### Heads-up
- Presets moved down two slots: Operator is now slot 5, and Flat / Bypass is slot 10 (no hotkey; pick it in the app or tray).
- Your saved presets keep working. Blast suppression and StepSense start switched off on them; turn them on in the Compressor and Equalizer tabs.

### Requirements
Equalizer APO, ReaPlugs VST x64 (`reacomp-standalone.dll`) and LoudMax VST (`LoudMax64.dll`). See the README for links.
