# Dojo — Surface Lexicon

An installable PWA built from your DOJO workbook: **20 executive phrases** and **151 refinements** from your own speaking practice, turned into a daily drill.

Works offline. Light and dark. Everything stored on your device.

---

## Install on your iPhone

1. Upload all eight files to a public GitHub repo root — `index.html`, `manifest.webmanifest`, `sw.js`, the four `icon-*.png` files, and this README.
2. **Settings → Pages → Deploy from a branch → main / (root)**.
3. Open the URL **in Safari** → Share → **Add to Home Screen**.

On Android, Chrome → menu → **Install app**.

---

## Adding new sheet tabs — two ways

**The easy way — no code.** In Google Sheets, select the rows of your new tab (headers included, it skips them), copy, then in the app go to **More → Add a new sheet**, paste, label it (e.g. `12 Sep`) and tap Add.

A copy from Sheets carries an invisible tab between each column and a newline between each row, so one spreadsheet row stays one row here — it does not run together. A **live preview** under the box tells you what it parsed (`2 rows · 3 columns`) before you commit. If a mobile clipboard ever flattens the columns, the preview says so rather than importing nonsense; separate the columns with a `|` in that case. Comma-separated text with quoted cells also works.

- 3 columns → treated as refinements: *your line · natural version · pattern to learn*
- 5+ columns → treated as lexicon rows: *batch · phrase · meaning · use when · example · function*

It auto-sorts each new line into one of the nine habit families, ignores duplicates, and **survives future updates to the app file** — pasted rows live separately from the built-in data, so re-uploading a new `index.html` won't wipe them. New rows are also prioritised in your next few sessions.

**The other way.** Send me the updated workbook in this thread and I'll regenerate `index.html` with everything baked in. The data block is at the top of the file between `═══ DOJO DATA ═══` and `═══ END DOJO DATA ═══`, so it's also easy to hand-edit.

---

## How it works

**Five drill types, and it escalates.** The same item gets harder as you get better:

| | Correction lines | Lexicon phrases |
|---|---|---|
| 1st time | **Spot the natural one** — two versions, one tap | **Cloze** — fill the blank in the example |
| 2nd time | **Supply the missing words** | |
| after that | **Rebuild the line** — say or type the natural version | **Situation → phrase** — the moment is described, you produce the phrase |

Plus **Say it out loud**, which uses the microphone, transcribes you, and scores the match.

**Why this order.** Recognition is easy and builds an ear; production is hard and is what you actually need in a meeting. Starting at production is demoralising and starting at recognition and staying there is useless, so the app moves each item along on its own schedule.

**The two-line block.** Every correction shows what you said with the dropped words struck through, above the natural version with the new words highlighted. Seeing exactly which two words changed is far stickier than reading two whole sentences.

**Nine habit families.** Your 151 corrections aren't random — they cluster. Word choice (33), fixed expressions (30), prepositions (23), compression (19), register (13), directness (11), structure (9), verb and tense (7), articles (6). **Stats** ranks these by your actual drill accuracy, weakest first. Fix a habit and dozens of future sentences fix themselves.

**Carry into today.** Three phrases on the home screen to deliberately use before the day ends, with a tap to log when you actually said one. This is the part that moves a phrase from *known* to *available*, and it's the only thing here that happens outside the app.

**Spaced repetition.** Missed → back today. Got it → the gap roughly doubles. Easy → weeks out. "Installed" on the home ring means you've recalled it correctly across three weeks of spacing.

---

## Using it well

- **Say every answer out loud before revealing**, even under your breath. Silent reading does a fraction of the work — the target skill is speech.
- Five to ten minutes daily beats an hour on Sunday. The spacing is doing the work; you just have to show up.
- When a line feels obvious, still say it. Fluency is speed of retrieval, not knowledge.
- Write your own line in each phrase's detail screen using something real from your week. A phrase attached to your own context surfaces far more reliably.
- Read **Stats → weakest habits** monthly. That's your syllabus.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app — data, styles and logic |
| `manifest.webmanifest` | Install metadata |
| `sw.js` | Offline caching |
| `icon-180.png` | iOS home screen icon |
| `icon-192.png` / `icon-512.png` / `icon-maskable.png` | PWA and Android icons |

**More → Copy backup** puts your full progress on the clipboard. Worth doing before you re-upload a new `index.html`.
