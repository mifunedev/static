# Brain and hand demo

Each revision has its own folder. Add a new folder for a new revision. Do not overwrite an earlier one.

Use `r3`. It is the lead video. It says that Always On is available, so publish it when Always On is live. `r2` is an older version with the same Always On line. It stays here as history. `r6` is the newest version, for review. It does not replace `r3`. `r5` is the version before it, with the same sound and another cover.

| Revision | Length | What changed |
|---|---|---|
| `r6` (newest, for review) | 52 s | A new cover and its fade. The 1920x1080 cover is the only thumbnail to use. All else is that of `r5` |
| `r5` (earlier version) | 52 s | The pictures of `r4`. Line 1 has a new voice take, because r4 says "Mifune" wrong |
| `r4` (earlier version) | 52 s | Current Console labels and icons, "computer" wording, new narration, cover, thumbnail and end card |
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

## About r6

- The cover is new, with its fade into the first scene. The words, the sound, the captions and their times are those of `r5`.
- The operator chose the cover on 2026-12-29.
- On 2026-12-29 the operator said that this video, `r6`, is posted to YouTube. It was posted on the Mifune YouTube channel on 2026-12-29, with the cover in `r6/`: https://www.youtube.com/watch?v=RP09lShmIVg
- The new cover shows the app of this video in a browser window, with "Brain resumed" and "Hand paired". The window is a drawing with an example address.
- The fade ends at 4.33 s. From there to 8.33 s the content of the picture is the same as in r5, but it was encoded again. From 8.33 s to the end the picture is identical to r5.
- During the 0.37 s fade after the cover, the faint caption "on-demand cloud computers." crosses the label "Hand paired". The fade itself is as in r5.
- There is one thumbnail: the 1920x1080 cover. A 1280x720 version is also in the repository, but no page offers it.
- The sound is that of r5, so the points about the voice of r5 are also true for r6. Our checks did not include listening. The voice is synthetic.
- Publish r6 only after Console 1.32.0 and Always On are live in production.
- check-render.py does not pass: r6 has the same 29 frame changes over its limit of 8.0 as r5 and r4, highest 43.18 at frame 435. All of them are after 8.33 s, in the unchanged part. The new cover adds none. The operator accepted this exception for r4 on 2026-12-28.
- The check for private values (checkblur) passes on the opening, frames 0 to 259.
- The other points about the pictures under "About r4" are also true for r6, except for the cover.
- The video is 52.3 seconds long, 1920x1080, in 16:9 only. Captions are burned in, and there is no caption file. `r6/narration.md` has the text and the start times.

## About r5

- The pictures, the captions, the cover and the thumbnail are the same as in `r4`. Only the voice of line 1 changed, because r4 says "Mifune" wrong. Lines 2 to 7 are those of r4.
- On 2026-12-29, after the review links were sent, the operator said: "Latest round is good for now." Our checks did not include listening. The operator chose the spoken spelling Muh-foon. The voice is synthetic.
- The longest rough stretch in line 1 of r5 is 160 ms, equal to the longest in r4 lines 2 to 7. Our old limit is 150 ms.
- Publish r5 only after Console 1.32.0 and Always On are live in production.
- check-render.py does not pass: r5 has the same 29 frame changes over its limit of 8.0 as r4, highest 43.18. `r4/frame-changes.md` lists each one with its cause. The operator accepted this exception for r4 on 2026-12-28.
- The other points about the pictures under "About r4" are also true for r5: edited labels and icons, checklock, cut waits, moved columns, the dashboard, the removed Always On notice, the `agro hands` commands, and what is blurred or visible.
- The video is 52.3 seconds long, 1920x1080, in 16:9 only. Captions are burned in, and there is no caption file. `r5/narration.md` has the text and what changed in the sound.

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
