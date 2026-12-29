# Agent team demo, r2

Status: an earlier version. `../r3` is the newest version, for review. It has the same pictures and new voice takes.

The video shows one real run, made on 2026-12-28. One message gives a lead agent two website tasks. Two agents do them at the same time, and both changes go live on mifune.dev.

| File | What it is |
|---|---|
| `mifune-agent-team-demo-r2-16x9.mp4` | The video: 53.7 s, 1920x1080, 30 frames per second, 16:9 only |
| `cover-1920x1080.png` | Cover |
| `thumb-16x9-a.png` | Thumbnail, 1280x720 |
| `contact-sheet.png` | One picture for every 2 s of the video |
| `captions.srt` | The captions. They are also burned in, and they equal the script |
| `narration.md` | The script and its times |
| `scenes.md` | The source of each scene, what it proves, and the evidence for each claim |
| `frame-changes.md` | The large picture changes and their causes |

## Open points

- `check-render.py` does not pass: 4 frame changes are over its limit of 8.0. Round accepted as good for now; the 4 frame changes were disclosed and not mentioned separately.
  - Frame 338 (0:11.27, 8.132) and frame 340 (0:11.33, 8.037): a drawn move in scene 2, where the two task lines grow.
  - Frame 1344 (0:44.80, 135.263): the live page turns dark.
  - Frame 1381 (0:46.03, 133.962): the live page turns light.
- The operator watched r2 on 2026-12-28 and said that the latest round is good. There are two audio problems: "Mifune" is said wrong. The operator chose the spoken spelling Muh-foon. The voice is also scratchy in some places. At 0:27 the local transcription heard "build and test" for "Builds and tests". The voice is synthetic.

## What was edited

- **Live page.** Scene 8 is a recording of the live page at 3x speed, captured frame by frame, with a drawn pointer and a drawn browser window. The clicks and the theme changes are real.
- **Removed sentence.** One public sentence about the source file was removed from the picture of the live page.
- **Private values.** Private values are cut to "[...]" in the terminal text. On the GitHub pages a grey block covers the account name. The check for private values passes on all 1611 frames, and it catches a computer name that was planted as a test.
- **Waits.** Waits are cut and marked with yellow chips.
- **Terminal text.** The words are from the recording of the run, drawn again in large letters.
- **Merged pages.** The pictures of the merged pages are from later that day.

## Merges

The video says "Both are merged". It makes no claim about who merged. "Nothing goes live until you approve" describes a rule in the message to the agents, not a technical lock.
