# Agent team demo

Each revision has its own folder. Add a new folder for a new revision. Do not overwrite an earlier one.

This is the second video. It comes after `videos/brain-hand-app/r3`.

| Revision | Length | What it shows |
|---|---|---|
| `r3` (newest, for review) | 53.7 s | The pictures of `r2` with new voice takes, because r2 says "Mifune" wrong and has some voice scratchiness |
| `r2` (earlier version) | 53.7 s | One message gives a lead agent two website tasks. Two agents work at the same time, both changes are merged, and both are live |
| `r1` (earlier version, unchanged) | 96 s | One message gives a supervisor two tasks. The video follows task 1 step by step and shows both pull requests, ready for review |

## About r3

- On 2026-12-29 the operator said that this video, `r3`, is posted to YouTube. It was posted on the Mifune YouTube channel on 2026-12-29, with the original cover, `r3/cover-1920x1080.png`: https://www.youtube.com/watch?v=smC12TBf_A4
- The pictures, the captions, the words, the cover and the thumbnail are the same as in `r2`. Only the voice changed.
- On 2026-12-29, after the review links were sent, the operator said: "Latest round is good for now." Our checks did not include listening. The operator chose the spoken spelling Muh-foon. The voice is synthetic.
- By our measurement, lines 3 and 4 of r3 are still rougher than brain-hand r4. The other lines are inside its range. Lines 5 (170 ms) and 7 (160 ms) are over our old limit of 150 ms for one rough stretch. We chose the takes with these same measures, so the better numbers do not prove that the scratchiness is gone.
- Why agent-team r2 measures rougher than brain-hand r4: The roughness is already in the raw takes from the speech service; our processing did not add it. In r2 the loudness of the voice flutters more, 30 to 75 times per second, in its low range (200 to 1000 Hz): median 8.7 % against 6.6 % in r4. The voice pulses are also a little less regular. This fits the word "scratchy", but it does not prove that this is what the operator hears: there are 8 lines against 6, with different texts, and 56 measures were compared.
- check-render.py does not pass: r3 has the same 4 frame changes over its limit of 8.0 as r2. Round accepted as good for now; the 4 frame changes were disclosed and not mentioned separately.
  - Frame 338 (0:11.27, 8.132) and frame 340 (0:11.33, 8.037): a drawn move in scene 2, where the two task lines grow.
  - Frame 1344 (0:44.80, 135.263): the live page turns dark.
  - Frame 1381 (0:46.03, 133.962): the live page turns light.
- The other points about the pictures and the words under "About r2" are also true for r3: the live page recording at 3x speed, the removed sentence, the private values, the cut waits, and what the video says about merges.

## About r2

- check-render.py does not pass: 4 frame changes over its limit of 8.0. Round accepted as good for now; the 4 frame changes were disclosed and not mentioned separately.
  - Frame 338 (0:11.27, 8.132) and frame 340 (0:11.33, 8.037): a drawn move in scene 2, where the two task lines grow.
  - Frame 1344 (0:44.80, 135.263): the live page turns dark.
  - Frame 1381 (0:46.03, 133.962): the live page turns light.
- The operator watched r2 on 2026-12-28 and said that the latest round is good. There are two audio problems: "Mifune" is said wrong. The operator chose the spoken spelling Muh-foon. The voice is also scratchy in some places. At 0:27 the local transcription heard "build and test" for "Builds and tests". The voice is synthetic.
- The live page in scene 8 is a recording at 3x speed, captured frame by frame, with a drawn pointer and a drawn browser window. One public sentence about the source file was removed from the picture.
- Private values are cut to "[...]" in the terminal text. On the GitHub pages a grey block covers the account name.
- Waits are cut and marked with yellow chips. The pictures of the merged pages are from later that day.
- The video says "Both are merged". It makes no claim about who merged. "Nothing goes live until you approve" describes a rule in the message to the agents, not a technical lock.
- The scenes come from the same real run as `r1`, on 2026-12-28. Scene 1 and the end card are graphics.
- Captions are burned in, and `r2/captions.srt` has them too. They equal the script.
- The check for private values passes on all 1611 frames, and it catches a computer name that was planted as a test.
- The video is 1920x1080, in 16:9 only. It has one 1280x720 thumbnail and one 1920x1080 cover.
- `r2/scenes.md` has the source of each scene and the evidence for each claim. `r2/frame-changes.md` lists the large picture changes.

## About r1

- Scenes 2 to 15 come from one real run on our Brain, made on 2026-12-28 with AGRO 0.58.0, Herdr 0.7.4 and Claude Code 2.1.358. Task 1 became mifunedev/website#194 and task 2 became mifunedev/website#195.
- Task 1 was ready 58 minutes after the message, and task 2 after 1 hour 48 minutes. Waiting time is cut. Some scenes are not in their real order. A restart of the Hand and commands that a guard refused are also cut.
- The terminal is cropped to the lines that matter, computer names and one sentence of the start message, about a private file, are blurred, and a snow effect is removed. The words are not changed.
- The operator approved both plans before the run. The video says this, and that agents wait for approval by default.
- The code review of task 1 raised one question. No agent changed it: the operator decides. The video says this.
- The steps of task 2 are not shown, only its tab and its finished pull request.
- The target card and the score cards are drawn from the advisor's real files. The pull request pictures were taken signed out, before each merge. Each pull request was ready for review before it was merged. The r1 narration says "We review each pull request, and decide whether to merge", and its thumbnail c says "YOU REVIEW + YOU MERGE". r2 makes no claim about who merges.
- The thumbnails use the detailed style of `videos/brain-hand-app/r3`. In thumbnail a, the three workers under each advisor are an illustration, not a count. Thumbnail b shortens the start message.
- The voice is synthetic. Captions are burned in.
- The 9:16 version (1080x1920) has its own phone layout. The sound, the captions and the facts are the same. Terminal text is wrapped to about 40 characters a line, and some lines and side panels are left out.
