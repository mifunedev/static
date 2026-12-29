# Frame changes in brain-hand-app r4

check-render.py does not pass: 29 frame changes over its limit of 8.0, highest 43.18; r3 has 24, highest 43.7. The operator accepted this exception on 2026-12-28.

- The value is the mean grey difference between a frame and the frame before it, at 160x90 pixels, from 0 to 255.
- Frame 0 is the first frame. The video has 1569 frames at 30 frames per second.
- Each cause comes from looking at the frames before and after the change in `agro-brain-hand-app.mp4`.
- Values are rounded to one decimal. Frame 283 shows as 8.0 but is just over the limit.
- Frames 434 and 519 are between listed frames, but they are not over the limit.

| Frame | Time | Value | Cause |
|---|---|---|---|
| 283 | 9.43 s | 8.0 | Camera zooms out from the computers list |
| 286 | 9.53 s | 9.6 | Page change from the computers list to the Brain's page, while the camera zooms out |
| 426 | 14.20 s | 9.5 | Camera zooms in on the Brain's page |
| 427 | 14.23 s | 8.5 | Camera zooms in on the Brain's page |
| 428 | 14.27 s | 8.8 | Camera zooms in on the Brain's page |
| 429 | 14.30 s | 8.8 | Camera zooms in on the Brain's page |
| 430 | 14.33 s | 9.1 | Camera zooms in on the Brain's page |
| 431 | 14.37 s | 9.5 | Camera zooms in on the Brain's page |
| 432 | 14.40 s | 18.9 | The page starts to turn pale as the Resume dialog opens, while the camera zooms in |
| 433 | 14.43 s | 27.8 | The page turns paler and the Resume dialog fades in, while the camera zooms in |
| 435 | 14.50 s | 43.2 | The page turns fully pale and the Resume dialog turns almost solid, while the camera zooms in |
| 436 | 14.53 s | 10.1 | Camera zooms in; the dialog is still slightly see-through |
| 437 | 14.57 s | 11.2 | Camera zooms in; the dialog becomes solid |
| 438 | 14.60 s | 8.7 | Camera zooms in with the dialog open |
| 439 | 14.63 s | 8.1 | Camera zooms in with the dialog open |
| 516 | 17.20 s | 35.0 | The Resume dialog closes: the pale page turns dark and the dialog fades |
| 517 | 17.23 s | 20.4 | The Resume dialog fades further, while the camera starts to move |
| 518 | 17.27 s | 16.3 | The Resume dialog fades further, while the camera moves |
| 520 | 17.33 s | 17.5 | The Resume dialog is gone and the page is fully dark, while the camera moves |
| 521 | 17.37 s | 9.2 | Camera moves back to the top left of the Brain's page, after the dialog closed |
| 522 | 17.40 s | 10.0 | Camera moves back to the top left of the Brain's page, after the dialog closed; the button text changes from "Resuming…" to "Resume" |
| 523 | 17.43 s | 10.7 | Camera moves back to the top left of the Brain's page, after the dialog closed |
| 524 | 17.47 s | 10.4 | Camera moves back to the top left of the Brain's page, after the dialog closed |
| 525 | 17.50 s | 10.0 | Camera moves back to the top left of the Brain's page, after the dialog closed |
| 526 | 17.53 s | 9.6 | Camera moves back to the top left of the Brain's page, after the dialog closed |
| 527 | 17.57 s | 9.3 | Camera moves back to the top left of the Brain's page, after the dialog closed |
| 528 | 17.60 s | 8.5 | Camera moves back to the top left of the Brain's page, after the dialog closed |
| 671 | 22.37 s | 8.7 | Camera zooms out from the Brain's page, now running |
| 1223 | 40.77 s | 11.5 | Cut from the Hand's page to the usage dashboard |
