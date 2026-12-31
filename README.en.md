# MeloEQ

**English** | [简体中文](README.md)

MeloEQ is a single-file, browser-based parametric EQ tuner. Shape the curve, save and share presets, export an Equalizer APO config, and let an AI suggest your next move.

Try it online: **<https://jerry497688.github.io/meloeq/>** — or download `index.html` and open it in any modern browser. No install, no backend, no network requests, no dependencies.

![MeloEQ screenshot](docs/screenshot.png)

## What it does

- **Parametric EQ, 4 to 20 bands.** Starts with 10 octave-spaced bands (31 Hz – 16 kHz); add or remove bands and edit each band's center frequency, Q and gain.
- **Two ways to tune.** Drag the dots on the curve, or click any dB value to pick from a −12…+12 grid in 0.5 dB steps. The `±` buttons are still there for quick nudges.
- **The curve is the truth.** The plot is the summed RBJ peaking response of all bands, and every dot sits on the total response. Hover a frequency label to compare a band's own gain with the actual response at that point.
- **Six built-in presets** for common tastes — see the table below.
- **Presets as files.** Export one preset (`.meloeq.json`) or all of them (`.meloeq-pack.json`). Import via button, multi-select or drag & drop; duplicate names are renamed automatically and legacy `omeneq-preset` files still work.
- **Equalizer APO export.** One click copies or downloads `meloeq.txt`, with the preamp computed from the true peak of the curve (dense local sampling around every band plus a 0.15 dB safety margin).
- **AI tuning.** The dialog packs your current curve, listening notes and constraints into a prompt. Paste any AI's JSON reply back and it becomes a preset.
- **No build, no backend, no dependencies.** One static HTML file that also works on narrow screens.
- **Private by design.** No API keys, no network calls, no tracking; everything stays in your browser's localStorage.

## Built-in presets

| Preset | Best for | What it does | Auto preamp |
|---|---|---|---|
| **Pop · Vocal forward** (default) | Mandopop, vocal-led tracks | +1.5 to +2.5 dB in the lows, −3.5 dB around 250 Hz to clear mud, +2.5 dB at 2 kHz for presence, gentle highs | −2.9 dB |
| **Bass · Atmospheric** | Electronic, hip-hop, soundtracks | +3.5 to +4.5 dB at 62–125 Hz, mids untouched, light treble lift | −5.6 dB |
| **Clear · Detailed** | Instrumental, female vocals, acoustic | Lows trimmed slightly, +2 to +3 dB at 4–16 kHz for detail and air | −3.2 dB |
| **Warm · Easy listening** | Long sessions, sensitive ears | +1 to +2 dB in the low mids, treble rolled off for a soft, non-fatiguing sound | −2.5 dB |
| **Night · Low volume** | Late-night listening below 30% volume | Loudness compensation: +3 dB bass, +2 dB air, mids slightly recessed | −3.1 dB |
| **Flat · Reference** | A/B comparison baseline | Everything at 0 dB | 0.0 dB |

## Quick start

1. Open the [online version](https://jerry497688.github.io/meloeq/) or `index.html` locally.
2. Pick a preset on the left, or drag the dots / click values to fine-tune. Hit **Save current as my preset** when it sounds right.
3. Click **Download APO config** to get `meloeq.txt`, drop it into `C:\Program Files\EqualizerAPO\config\`, and add this line to the end of `config.txt` in the same folder:

   ```
   Include: meloeq.txt
   ```

   Equalizer APO reloads automatically, and from then on every sound routed through that output device — music players, browsers, games — goes through your EQ.
4. Next time you tweak the curve, just download `meloeq.txt` again and overwrite the old file. Changes take effect in about half a second.

> This page edits and exports — it does not change system audio by itself. To EQ your desktop, install [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) once. Before you do, set any built-in audio enhancements (DTS, Dolby, etc.) to off or flat so the two don't stack.

## Preset format

```json
{
  "format": "meloeq-preset",
  "version": 1,
  "name": "Pop · Vocal forward",
  "description": "Universal · forward vocals, solid lows, smooth highs",
  "target": "universal",
  "bands": [
    { "f": 31, "q": 1.4, "g": -3 },
    { "f": 62, "q": 1.4, "g": 1.5 }
  ],
  "app": "MeloEQ 0.1 (html)",
  "createdAt": "2026-12-31T05:00:00.000Z"
}
```

- `bands` accepts 4–20 entries; `f` 20–20000 Hz, `q` 0.1–20, `g` −12…+12 (0.5 dB steps).
- Exporting everything uses `format: "meloeq-pack"` with a `presets` array.
- Imports are validated and sanitized (control characters, out-of-range gains, duplicate frequencies); invalid files are rejected with a message.

## AI tuning

![AI tuning dialog](docs/ai-tune.png)

1. Click **AI 调音** (AI tuning) in the top bar and describe what you hear — type it or tap the quick chips (e.g. "mids are a bit muddy, bass lacks weight"). Pick a listening device if you like.
2. Click **复制调音请求** (Copy tuning request) and paste it into any AI chat.
3. Paste the JSON the AI replies with (inside a ```` ``` ```` block or not) into step 3 and click **应用为我的预设** (Apply as my preset).

The request already carries the current curve as JSON, your feedback, the expected output format and seven tuning constraints. Whatever comes back goes through the same validation as a file import.

## Privacy and security

- No API keys, credentials or account data of any kind. The page makes no network requests — no `fetch`, `XHR`, `WebSocket` or external assets.
- The only external interactions are user-initiated: writing to the clipboard, downloading a file, reading a local file you picked.
- Data lives in two localStorage keys: `meloeq.custom.v1` (your presets) and `meloeq.state.v1` (current curve).

## Limitations

- The page does not control desktop audio directly; it pairs with Equalizer APO for that.
- Players using WASAPI exclusive mode bypass Equalizer APO and are neither affected nor controllable.
- Custom presets are stored per browser origin: switching browsers, clearing site data or moving to another URL means they won't be there. The six built-in presets are hard-coded and always available — use **Export all** to back yours up.
- No desktop app with live system-wide takeover is included.

## License

[MIT](LICENSE)
