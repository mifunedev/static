# Agent team demo, r3

Status: the newest version, for review. It has the pictures, the captions and the words of `../r2`. Only the voice changed.

On 2026-12-29 the operator said that this video, `r3`, is posted to YouTube. It was posted on the Mifune YouTube channel on 2026-12-29, with the original cover, `cover-1920x1080.png`: https://www.youtube.com/watch?v=smC12TBf_A4

| File | What it is |
|---|---|
| `mifune-agent-team-demo-r3-16x9.mp4` | The video: 53.7 s, 1920x1080, 30 frames per second, 16:9 only |
| `cover-1920x1080.png` | Cover, the same as in r2 |
| `thumb-16x9-a.png` | Thumbnail, 1280x720, the same as in r2 |
| `captions.srt` | The captions, the same as in r2. They are also burned in |
| `narration.md` | The script and its times |

`../r2/scenes.md` has the source of each scene and the evidence for each claim. `../r2/frame-changes.md` lists the large picture changes. Both are also true for r3.

## Open points

- `check-render.py` does not pass: 4 frame changes are over its limit of 8.0, the same as in r2. Round accepted as good for now; the 4 frame changes were disclosed and not mentioned separately.
  - Frame 338 (0:11.27, 8.132) and frame 340 (0:11.33, 8.037): a drawn move in scene 2, where the two task lines grow.
  - Frame 1344 (0:44.80, 135.263): the live page turns dark.
  - Frame 1381 (0:46.03, 133.962): the live page turns light.
- On 2026-12-29, after the review links were sent, the operator said: "Latest round is good for now." Our checks did not include listening. The operator chose the spoken spelling Muh-foon. The voice is synthetic.

## The voice

- By our measurement, lines 3 and 4 of r3 are still rougher than brain-hand r4. The other lines are inside its range. Lines 5 (170 ms) and 7 (160 ms) are over our old limit of 150 ms for one rough stretch. We chose the takes with these same measures, so the better numbers do not prove that the scratchiness is gone.
- Why agent-team r2 measures rougher than brain-hand r4: The roughness is already in the raw takes from the speech service; our processing did not add it. In r2 the loudness of the voice flutters more, 30 to 75 times per second, in its low range (200 to 1000 Hz): median 8.7 % against 6.6 % in r4. The voice pulses are also a little less regular. This fits the word "scratchy", but it does not prove that this is what the operator hears: there are 8 lines against 6, with different texts, and 56 measures were compared.
- `narration.md` has more about the takes and the checks.

## What was edited

- The live page in scene 8 is a recording at 3x speed, captured frame by frame, with a drawn pointer and a drawn browser window. One public sentence about the source file was removed from the picture.
- Private values are cut to "[...]" in the terminal text. On the GitHub pages a grey block covers the account name.
- Waits are cut and marked with yellow chips. The pictures of the merged pages are from later that day.

## Merges

The video says "Both are merged". It makes no claim about who merged. "Nothing goes live until you approve" describes a rule in the message to the agents, not a technical lock.
