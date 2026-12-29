# Frame changes in agent-team r2

`check-render.py` does not pass: 4 frame changes are over its limit of 8.0, highest 135.263. Round accepted as good for now; the 4 frame changes were disclosed and not mentioned separately.

- The value is the mean difference between a frame and the frame before it.
- Frame 0 is the first frame. The video has 1611 frames at 30 frames per second.

## Over the limit

| Frame | Time | Value | Cause |
|---|---|---|---|
| 338 | 0:11.27 | 8.132 | A drawn move in scene 2: the two task lines grow. It is not a cut |
| 340 | 0:11.33 | 8.037 | The same drawn move |
| 1344 | 0:44.80 | 135.263 | The live page turns dark, a real theme change |
| 1381 | 0:46.03 | 133.962 | The live page turns light, a real theme change |

## Other changes, all below the limit

| Frame | Time | Cause |
|---|---|---|
| 237 | 7.90 s | Scene 2 (message) fades in, 8 frames |
| 320 | 10.67 s | The drawn move of scene 2 starts, frames 320 to 344: the other message lines fade out, then the two task lines grow and the first two lines go dim. Only frames 338 and 340 are over the limit |
| 407 | 13.57 s | Highlight on Task 1 |
| 461 | 15.37 s | Highlight on Task 2 |
| 495 | 16.50 s | Scene 3 (tabs) fades in, 8 frames |
| 518 | 17.27 s | The two tabs appear |
| 576 | 19.20 s | Wait cut, the side list appears |
| 630 | 21.00 s | Scene 4 (helper agent) fades in, 8 frames |
| 659 | 21.97 s | The helper agent line appears |
| 694 | 23.13 s | Wait cut |
| 709 | 23.63 s | The finished line appears |
| 798 | 26.60 s | Scene 5 (Hand) fades in, 8 frames |
| 846 | 28.20 s | The command appears |
| 885 | 29.50 s | Wait cut, exit code 0 |
| 915 | 30.50 s | The build line appears |
| 958 | 31.93 s | The tests line appears |
| 1020 | 34.00 s | Scene 6 (GitHub, open) fades in, 8 frames |
| 1052 | 35.07 s | The two GitHub pages appear |
| 1155 | 38.50 s | Scene 7 (GitHub, merged) fades in, 8 frames |
| 1178 | 39.27 s | The "Merged" marks appear |
| 1248 | 41.60 s | Scene 8 (live page) fades in, 22 frames |
| 1306 | 43.53 s | The view moves from the heading to the theme menu, 26 frames, at most 7.5 for one frame |
| 1392 | 46.40 s | The view moves back to the heading, 30 frames, at most 7.8 for one frame |
| 1521 | 50.70 s | Scene 9 (end card) fades in, 22 frames |
