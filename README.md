<p align="center">
  <img src="assets/goblin-banner-wide.jpg" width="100%" alt="The Aeis goblin">
</p>

<h1 align="center">Aeis v</h1>

<p align="center">
  Vocal chains for FL Studio and Ableton Live.
</p>

<p align="center">
  <a href="https://github.com/JulianRodriguezETH/aeis-v/releases/latest/download/Aeis-v-mac.zip">Download for Mac</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/JulianRodriguezETH/aeis-v/releases/latest/download/Aeis-v-windows.zip">Download for Windows</a>
  &nbsp;·&nbsp;
  <a href="https://aeisone.com">aeisone.com</a>
</p>

## About

Aeis v is a free desktop app that builds vocal chains for FL Studio and Ableton Live. Each time you press <kbd>Space</kbd> it makes a complete chain (EQ, compression, de-essing, delay, reverb, tuning, drive, width and loudness) and gives it a code name.

There are no presets. Every install has its own signature, so your chains sound like you and nobody else, while still fitting the genre you pick: trap, drill, rap, R&B, pop, reggaeton, afro or emo.

With live control on, the chain lands in your DAW the moment you generate: FL Studio's selected mixer insert, or the selected track in Ableton Live. Every knob is set to its exact value and then checked.

## Your voice

Add a take and Aeis v listens before it builds: the key of the song, where your voice sits, how sharp your S's are, the room noise. The chain is cut to fit, and the tuning follows the key.

## Your plugins

In FL Studio, Aeis v works with FL's own plugins out of the box. When it finds better ones on your computer, it uses them instead, each one measured knob by knob on a real FL Studio:

| Job | Plugin |
|---|---|
| Microphone | Acustica Audio Lava |
| Tuning | Antares Auto-Tune Pro |
| Drive | Soundtoys Decapitator |
| Width | Soundtoys MicroShift |
| Delay | Soundtoys EchoBoy |
| Reverb | Soundtoys SuperPlate, Little Plate |

With Lava, pick your own microphone and the one you want to sound like once; Aeis v sets how much of it you hear and the distance on every chain. FabFilter Pro-Q, Pro-C and Pro-DS are next. Plugins are re-measured every three months.

In Ableton Live, Aeis v builds the chain with Live's own devices (EQ Eight, Compressor, Limiter and more), checked on Live 12 Suite.

<p align="center">
  <img src="assets/banner.jpg" alt="The goblin on his beach at night, his ship behind him">
</p>

## Using it

- <kbd>Space</kbd> generates a new chain.
- <kbd>←</kbd> and <kbd>→</kbd> step through the chains you have made.
- Locks keep the EQ, the compressor, the delay, the reverb or the colour while the rest changes.
- <kbd>B</kbd> compares your vocal with and without the chain.
- <kbd>S</kbd> saves the chain as an `.fst` mixer preset (FL Studio), which you can drag onto any insert.
- Every chain has a code. Copy it to share your sound; paste someone's code to load theirs.
- *Mixing* gives full tails; *Recording* keeps the chain light so you can track through it.

## Install

| | File | Notes |
|---|---|---|
| macOS | [Aeis-v-mac.zip](https://github.com/JulianRodriguezETH/aeis-v/releases/latest/download/Aeis-v-mac.zip) | Apple Silicon. Signed and notarized by Aeis LLC. |
| Windows (beta) | [Aeis-v-windows.zip](https://github.com/JulianRodriguezETH/aeis-v/releases/latest/download/Aeis-v-windows.zip) | 64-bit. Live control needs the free [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html). |

Unzip it and open Aeis v. In Settings, pick FL Studio or Ableton Live.

## Live control

A one-time setup. The app guides you through it on first launch.

1. Turn on a virtual MIDI port. On a Mac: Audio MIDI Setup → Window → Show MIDI Studio → IAC Driver → *Device is online*. On Windows: open loopMIDI and add a port.

**FL Studio**

2. Install the FL script from the app.
3. In FL Studio: Options → MIDI settings → choose the port as input → Controller type *Aeis v Live* → Enable.
4. Save the template from the app, drag it onto a mixer insert and keep that insert selected.

**Ableton Live**

2. Install the Ableton script from the app.
3. Restart Live → Settings → Link, Tempo & MIDI → Control Surface *Aeis* → Input: the port from step 1.
4. Select your vocal track.

With both DAWs open, only the one picked in Settings follows; the other is left alone. The button at the top shows which one is live.

## Images

The sticker, the banner and the wallpapers are in [`assets/`](assets) and [`wallpapers/`](wallpapers).

## Notes

- Aeis v is free. If you want to support it, there is [Aeis 1](https://aeisone.com/aeis1/), a one-time US$4.99.
- This repository hosts the downloads. The app is closed source.
- Found a problem? Open an [issue](https://github.com/JulianRodriguezETH/aeis-v/issues) with your DAW version and your system.

## Español

Aeis v es una app gratis que crea cadenas de voz para FL Studio y Ableton Live. Con <kbd>Espacio</kbd> genera una cadena completa, con la firma propia de tu instalación y ligada al género que elijas, y con el control en vivo el mixer de FL o la pista seleccionada en Ableton se ajusta sola. Escucha tu toma para encontrar la tonalidad y ajustar la cadena a tu voz. En FL Studio funciona con los plugins nativos y, si los tienes, usa Auto-Tune Pro y los Soundtoys; en Ableton usa los dispositivos de Live.

---

<p align="center">
  <sub>© Aeis LLC. All artwork is original.<br>
  FL Studio is a trademark of Image-Line. Ableton and Ableton Live are trademarks of Ableton AG. Auto-Tune is a trademark of Antares; Lava is a product of Acustica Audio; Decapitator, EchoBoy, SuperPlate, Little Plate and MicroShift are trademarks of Soundtoys.<br>
  Aeis v is not affiliated with any of them.</sub>
</p>
