# Brain and hand demo

Each revision has its own folder. Add a new folder for a new revision. Do not overwrite an earlier one.

Use `r3`. It is the lead video. It says that Always On is available, so publish it when Always On is live. `r2` is an older version with the same Always On line. It stays here as history. `r4` is a newer version, for review. It does not replace `r3`.

| Revision | Length | What changed |
|---|---|---|
| `r4` (for review) | 52 s | Current Console labels and icons, "computer" wording, new narration, cover, thumbnail and end card |
| `r3` (lead video) | 49 s | Three raspy narration lines replaced |
| `r2` | 49 s | "Brain node" and "hand node" wording, live usage dashboard, Herdr and Always On lines, new cover and thumbnail |
| `r1` | 45 s | First version, with a title banner and a sample app |

## About r3

- The video is 49 seconds long, 1920x1080, in 16:9 only. It has one 1280x720 thumbnail.
- The voice is synthetic. Captions are burned in.
- Some Console icons show as empty boxes, because the recording machine had no emoji font.
- The video says "node". The current wording is "computer".
- The video shows the older `agro hands` commands.
- Waits are cut, so the resume and the app start look faster than they are.
- The usage dashboard was filmed after the rest. Its title was edited to "Hand node usage". Its readings are real.
- When the video was recorded, the Console said that switching existing nodes to Always On was disabled. That notice was removed from the pairing shot. The greyed-out "Switch to Always On" button is briefly visible.
- The account name, node IDs and private IPs are blurred. Node names and the private app's address are visible.

## About r4

- Labels and icons in the real Console footage were edited to match Console 1.32.0.
- Publish r4 only after Console 1.32.0 and Always On are live in production.
- The operator watched r4 on 2026-12-28 and said that the latest round is good. There is one audio problem: "Mifune" is said wrong. The operator chose the spoken spelling Muh-foon. `r4/narration.md` has the text and the start times.
- check-render.py does not pass: 29 frame changes over its limit of 8.0, highest 43.18; r3 has 24, highest 43.7. `r4/frame-changes.md` lists each one with its cause. The operator accepted this exception on 2026-12-28.
- checklock does not pass and cannot detect a 1 px label shift; it skipped four boxes. It is our own check of label positions.
- The video is 52.3 seconds long, 1920x1080, in 16:9 only. It has one 1280x720 thumbnail and one 1920x1080 cover. `r4/contact-sheet.png` shows frames from the whole video.
- The voice is synthetic. Captions are burned in, and there is no caption file.
- Waits are cut, so the resume and the app start look faster than they are. Still parts were held or trimmed to fit the narration.
- A few columns in the computers list moved by up to 24 pixels, to fit the new labels. Their positions are an approximation of the real page.
- The usage dashboard was filmed after the rest. Its title was edited to "Hand usage". Its readings are real.
- When the video was recorded, the Console said that switching existing nodes to Always On was disabled. That notice was removed from the pairing shot. The footage also has a greyed-out "Switch to Always On" button. It was not seen in the r4 frames that were sampled, but not every frame was viewed for it.
- The video still shows the `agro hands` commands. The source of Console 1.32.0 has the same commands.
- The account name, computer IDs and private IPs are blurred. Computer names and the private app's address are visible.
