# Agent team demo

Each revision has its own folder. Add a new folder for a new revision. Do not overwrite an earlier one.

This is the second video. It comes after `videos/brain-hand-app/r3`.

| Revision | Length | What it shows |
|---|---|---|
| `r2` (current version, for review) | 53.7 s | One message gives a lead agent two website tasks. Two agents work at the same time, both changes are merged, and both are live |
| `r1` (earlier version, unchanged) | 96 s | One message gives a supervisor two tasks. The video follows task 1 step by step and shows both pull requests, ready for review |

## About r2

- check-render.py does not pass: 4 frame changes over its limit of 8.0. The operator has not decided on this yet.
  - Frame 338 (0:11.27, 8.132) and frame 340 (0:11.33, 8.037): a drawn move in scene 2, where the two task lines grow.
  - Frame 1344 (0:44.80, 135.263): the live page turns dark.
  - Frame 1381 (0:46.03, 133.962): the live page turns light.
- The operator watched r2 on 2026-12-28 and said that the latest round is good. There are two audio problems: "Mifune" is said wrong. It must be said as in `mifune-architecture-15s`. The voice is also scratchy in some places. At 0:27 the local transcription heard "build and test" for "Builds and tests". The voice is synthetic.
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
