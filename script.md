# Narration script — "One Tuesday, twice" v2

Two tracks, one per act. Generate each in ElevenLabs as a single clip and save it **next to index.html** with exactly these filenames:

| Act | Filename | Target length |
|---|---|---|
| Today | `narration-today.mp3` | 84 to 88 seconds |
| With OROS | `narration-with-oros.mp3` | 84 to 88 seconds |

When both files are present the page uses the audio as its clock, so the day stretches to fit the track. If a file is missing the page runs on its own timer with captions only.

## Voice direction

- One voice for both acts. Australian, natural, unhurried, dry. Never salesy, never "explainer video".
- Model: Eleven Multilingual v2 or v3. Stability around 55 to 65, similarity around 75, style low (under 20), speaker boost on.
- Pace: deliberate. Each line lands, then silence. The pauses are written in as `<break>` tags; keep them. ElevenLabs caps one break at 3 seconds, so longer pauses are chained.
- Read the clock times as words: "five-forty", "seven-ten", "nine-twenty-five".
- The quote "While you're there" is the foreman's line. A slight shift in tone, not a character voice.

## Timing map

The day is 85 seconds long on screen. Each beat needs to start near these marks so the voice lands on the picture. The breaks below are sized for roughly 2.5 words per second. If your first render lands a beat more than three seconds early or late, trim or extend the break before it and re-render. Being a second or two out is fine; captions follow the picture, not the audio.

| Beat | Clock | Starts at |
|---|---|---|
| 1 Pre-start | 05:40 | 0:03 |
| 2 Latent condition | 07:10 | 0:11 |
| 3 Hold point | 09:25 | 0:23 |
| 4 Head contractor call | 12:05 | 0:37 |
| 5 Verbal instruction | 14:50 | 0:51 |
| 6 Knock-off | 17:30 | 1:05 |
| 7 Progress claim | 21:00 | 1:20 |

---

## Track 1 — Today (`narration-today.mp3`)

Paste this whole block into ElevenLabs:

```
<break time="2.5s" />
Five-forty. Your project manager is already on the phone. Three zones. Eleven machines. A plan that lives in one head.
<break time="2.5s" />
Seven-ten. The cut hits fill it shouldn't have. Your site engineer takes a photo and makes a call. Then the day moves on. Nobody writes the notice.
<break time="3s" /><break time="1.5s" />
Nine-twenty-five. The consultant's late for the hold point. Five of your machines wait. Nobody writes down for how long.
<break time="3s" /><break time="3s" /><break time="2s" />
Midday. The head contractor wants volumes. Your answer is a guess.
<break time="3s" /><break time="3s" /><break time="3s" />
Ten to three. "While you're there." Your grader does the laydown. No docket, so no job.
<break time="3s" /><break time="3s" /><break time="2s" />
Five-thirty. Everyone goes home. Your site engineer stays, rebuilding Tuesday from memory.
<break time="3s" /><break time="3s" /><break time="3s" />
Month end. Three things happened today the client should pay you for. One made your claim. At half.
```

## Track 2 — With OROS (`narration-with-oros.mp3`)

Paste this whole block into ElevenLabs:

```
<break time="2.5s" />
Five-forty. The plan is already on the board. Your project manager reads it instead of writing it.
<break time="3s" />
Seven-ten. The cut hits fill it shouldn't have. Your site engineer says what they see. Eight seconds. The notice is drafted before smoko.
<break time="3s" /><break time="1.5s" />
Nine-twenty-five. The consultant's late. Standby starts. So does the clock.
<break time="3s" /><break time="3s" /><break time="3s" />
Midday. The head contractor wants volumes. Your board already knows.
<break time="3s" /><break time="3s" /><break time="3s" />
Ten to three. "While you're there." Captured, docketed, sent for signature before your grader's finished.
<break time="3s" /><break time="3s" /><break time="2s" />
Five-thirty. The diary writes itself. Your site engineer goes home.
<break time="3s" /><break time="3s" /><break time="3s" /><break time="1s" />
Month end. Three things happened today the client should pay you for. Three made your claim. Evidence attached.
```

## After you export

1. Drop both MP3s into the repo folder beside `index.html`.
2. Open `index.html` locally, press play, and watch beat 3 (09:25) and beat 7 (the claim). If the voice is early or late by more than a few seconds, adjust the break before that beat and re-export.
3. Commit and push. GitHub Pages picks the files up within a minute or two.
