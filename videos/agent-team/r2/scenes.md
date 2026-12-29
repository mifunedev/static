# Scenes for agent-team r2

Status: for review. 16:9 only, 1920x1080, 30 frames per second, 53.7 s, 1611 frames.

Story: one message gives a lead agent two website tasks. Two agents work at the same time, the checks run on the Hand, both changes are merged, and both are live.

## Footage

| Name | What it is | When it was made |
|---|---|---|
| Terminal recording | A text recording of the real run on the Brain | From 08:44 UTC on 2026-12-28 |
| Open pages | Pictures of the GitHub pages of [pull request 194](https://github.com/mifunedev/website/pull/194) (task 1) and [pull request 195](https://github.com/mifunedev/website/pull/195) (task 2), signed out | 09:45 and 10:33 UTC, before each merge |
| Merged pages | Pictures of the same two pages, signed out | 20:53 UTC, after both merges |
| Live page recording | A recording of https://mifune.dev/principles, signed out | 21:12 UTC, after both merges |

The terminal recording is text, so each scene draws its real characters large. Only the rows that a scene needs are in the picture. "[...]" marks a removed private value. In scenes 2 and 5 the lines are broken again at the words. The words are the real words. The terminal recording is not in this repository.

## Scene list

| # | Start-end | On screen | Footage | What it proves | Cut, and how it is marked | Drawn or removed |
|---|---|---|---|---|---|---|
| 1 | 0.0-7.9 s | The cover. Its parts appear in order: lead agent, two agents, Hand, GitHub ("Waits until you approve", "Merged"), Live | None | Nothing. It is a graphic | Nothing | All drawn |
| 2 | 7.9-16.5 s | The sent message, large. Then the Task 1 and Task 2 lines grow. A highlight on Task 1 at "new page", then on Task 2 at "automatic theme". Labels: "Brain: your primary computer", "Lead agent (on screen: supervisor)" | Terminal recording | One message gave both tasks | Nothing. The last state is held | One private sentence between Task 1 and Task 2: "[...]". The large lines leave it out |
| 3 | 16.5-21.0 s | The tabs `advisor-87` and `advisor-57` appear. Then the side list with both activity marks moving, and "Both advisors are working". Labels: "Agent 1", "Agent 2" | Terminal recording, two parts | Two agents ran at the same time | 49 s between the parts. Yellow chip: "Wait cut" | Labels drawn |
| 4 | 21.0-26.6 s | "Agent(Build US-001 principles page)" starts, then "finished · 52s". The side list shows that agent 2 is still active. Labels: "Task 1", "Helper agent", "Agent 2 still at work" | Terminal recording, two parts | A helper agent wrote the page while agent 2 worked | About 28 min before the scene, for design and planning, and 50 s inside it. Chips: "28 minutes of planning cut", "Wait cut" | Labels drawn. Other rows of the screen are left out |
| 5 | 26.6-34.0 s | A small diagram, Brain to Hand. The real command `agro node exec ... gates.sh`. Then "completed (exit code 0)", "The production build passes" and "All 4659 tests pass". Label: "Runs on the Hand" | Terminal recording, four parts | The build and the tests of task 1 ran on the Hand and passed | About 4 min before it and 7 min inside it. Chips: "4 minutes cut", "7 minutes cut", then "Wait cut" | Diagram drawn. The Hand name in the command: "[...]" |
| 6 | 34.0-38.5 s | "Do not merge." from the real message, for 1 s. Then the GitHub page of each change with the green "Open" mark. Labels: "Task 1, ready", "Task 2, ready", "GitHub, Before the merge". Below: The message to the agents said: "Do not merge." | Terminal recording, open pages | The message had this instruction, and both changes waited on GitHub | 15 min of final checks for task 1, 50 min more for task 2. Chip: "Waiting time is cut" | A grey block covers the account name |
| 7 | 38.5-41.6 s | The same two pages, first "Open", then the purple "Merged" mark at the word "merged". Small label: "Task 1: 1 h 1 min after the message. Task 2: 1 h 51 min." | Open pages, merged pages | Both changes are merged. It does not prove who merged or approved, and the video makes no claim about that | Yellow chip: "Public pages, seen later that day" | A grey block covers the account name |
| 8 | 41.6-50.7 s | The live page in light. The theme menu opens. Dark: the page turns dark. Automatic: it turns light again. Labels: "Live on mifune.dev", "Recording of the live page, 3x speed" | Live page recording | A signed-out visitor can see both results | One piece with no cut, at a constant 3x speed. The first and the last picture are held | Browser window, address bar and pointer drawn. One public sentence about the source file removed |
| 9 | 50.7-53.7 s | End card, no speech | None | Nothing. It is a graphic | Nothing | All drawn |

## Order and limits

- The scenes are in the real order for each task. Scenes 6 and 7 group the two tasks: task 1 was merged before task 2 was ready.
- Scenes 4 and 5 follow task 1. The video never shows the tab of agent 2 from the inside, only its activity mark.
- The recording shows no typed approval of a merge, and neither does the video. The message says that both plans were approved in advance.
- The code review of task 1 raised one question about wording. No agent changed the text for it. The video does not show the review.
- A restart of the Hand happened during the run. The video does not show it.

## Timeline of the real run

| UTC, 2026-12-28 | Event | Source |
|---|---|---|
| 08:45:25 | Message sent | Terminal recording |
| 08:46:01 | Both tabs open | Terminal recording |
| 09:14:32 to 09:15:26 | The helper agent writes the page. Agent 2 is active | Terminal recording |
| 09:19:29 to 09:26:51 | The checks of task 1 run on the Hand | Terminal recording |
| 09:42:46 | Change 1 ready for review | [Pull request 194](https://github.com/mifunedev/website/pull/194) |
| 09:46:20 | Change 1 merged | Pull request 194 |
| 10:33:18 | Change 2 ready for review | [Pull request 195](https://github.com/mifunedev/website/pull/195) |
| 10:36:43 | Change 2 merged | Pull request 195 |
| 20:54 | Both changes seen on the live site, signed out | https://mifune.dev/principles |

There is one lead agent (called supervisor on screen) and two task agents (called advisors), all in Claude Code. Agent 1 also started helper agents. The video gives no total.

## The live page in scene 8

- The page was captured frame by frame: one screenshot for each frame, with the page animations stepped by 1/30 s. It is not a real-time screen recording.
- The clicks are real clicks on the live page. The pointer is drawn over it.
- The browser window and the address bar are drawn, with the real address.
- The recording shows the top half of the page view and ends above the first card.
- The picture shows a part of the page at a time, 1.47 times larger than the recording. The move of the view is made in the video. The page did not scroll.
- One public sentence about the source file was removed: it is covered with the background colour of the page.
- The theme changes were recorded with a daytime browser clock and a light device theme, so Automatic gives light.

## Claims

| Claim | Where | Evidence |
|---|---|---|
| On-demand cloud computers for AI agents | Cover, line 1 | [Website issue 191](https://github.com/mifunedev/website/issues/191), brand decision |
| Brain: your primary computer. Hand: separate task computer | Cover, lines 2 and 5 | Website issue 191, vocabulary |
| One message, two tasks | Cover, lines 1 and 2 | Scene 2 |
| A real website | Line 1 | Pull requests 194 and 195 change the website that serves https://mifune.dev |
| One tab for each task, two agents at the same time | Cover, line 3 | Scene 3: both activity marks move on the same screens |
| A helper agent writes the page | Line 4 | Scene 4 and pull request 194 |
| Task two moves ahead meanwhile | Line 4 | The side list in scene 4 and pull request 195 |
| Builds and tests run on a Hand | Line 5 | Scene 5: the command `agro node exec` |
| The build passes, and so does every test | Cover, line 5 | Scene 5: "The production build passes", "All 4659 tests pass on the PR head". For task 2, pull request 195 states 4660 of 4660 |
| Each change waits on GitHub | Line 6 | Scene 6; the ready and merge times on both pull requests |
| Nothing goes live until you approve | Cover, line 6 | The message in scene 2 says "Do not merge". Both production deployments came after the merges. This is a rule given to the agents, not a technical lock |
| Both are merged | Cover, thumbnail, line 7 | Pull requests 194 and 195 show "Merged". The video makes no claim about who merged |
| Both live, part of the website | Cover, lines 1, 7 and 8 | https://mifune.dev/principles; the theme menu there has Automatic |
| Dark, then Automatic, switches the theme back | Line 8 | Scene 8 |
| Herdr manages agent sessions | Cover | The tabs in scene 3 |
| Bring your own subscription or API key | End card | Website issue 191 |
| Works with the five named agents | End card | https://mifune.dev shows all five logos |
| Times "1 h 1 min" and "1 h 51 min" | Scene 7 | 08:45:25 to 09:46:20, and to 10:36:43 |
