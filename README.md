# One Tuesday, twice

The same Tuesday on a bulk earthworks site, played once the way your team runs it today, and once with OROS. Seven moments between pre-start and the progress claim. One number at the end: the money your team earned and never claimed.

Live: https://emiliebuilds.github.io/OROSLabs-Promo-Video/

A composite Tuesday. Every event on it happens on real sites every week. No company or person is named.

## Running it

- **Online:** open the link above.
- **Offline:** download this folder and double-click `index.html`. Fonts, logo and narration all sit beside the file. No network is needed after the page opens.
- Press **F** for fullscreen before you present.

## Presenter controls

| Key | Does |
|---|---|
| Space | Play or pause |
| Left / Right | Jump to the previous or next beat |
| T | Switch to the Today act at the same time of day |
| O | Switch to the With OROS act at the same time of day |
| C | Captions on or off |
| F | Fullscreen |

Hover the dots on the scrubber to see each beat's name and time. The film holds on the progress claim at the end and offers a replay; it does not loop.

## The money

All figures live in one place at the top of the script in `index.html`, in the `MONEY` object. They are illustrative and should be sanity-checked against current rates before a meeting.

| Item | Full value | Today claims | With OROS claims |
|---|---|---|---|
| Latent condition variation | $42,000 | $21,000 | $42,000 |
| Dayworks, laydown area | $5,400 | $0 | $5,400 |
| Standby, Pad 4, 100 min | $1,800 | $0 | $1,800 |
| **Total** | **$49,200** | **$21,000** | **$49,200** |

Change a number in `MONEY` and every counter, card and claim line updates.

## Narration

Two ElevenLabs tracks, `narration-today.mp3` and `narration-with-oros.mp3`. The script, voice direction and timing map are in `script.md`. When the files are present the audio is the clock. When they are missing the page runs on a timer with captions.

## Build

One self-contained HTML file drawing to a canvas, no dependencies, no build step. Assets in `assets/`: the OROS mark, icon, and the Archivo variable font.
