---

description: "Implementation tasks for the Bubble Pop Game"
---

# Tasks: Bubble Pop Game

**Input** [Implementation plan](plan.md) and [feature specification](spec.md)

**Prerequisites** [Research](research.md), [data model](data-model.md), [browser UI contract](contracts/browser-ui.md), and [quickstart](quickstart.md)

**Verification** Use the story checkpoints and quickstart for browser acceptance.

**Organization** Tasks follow the three user stories in priority order.

## Format

`- [ ] T### [US#] Description with file path`

Story labels apply to user story phases. The optional `[P]` marker applies to independent edits in separate files.

## Path Conventions

`index.html` is relative to the repository root. Links to the design artifacts are relative to this task list.

## Phase 1: Setup

- [X] T001 Create root-level `index.html` with the document metadata, device-width viewport, inline CSS, and a classic inline JavaScript script for direct-file and static HTTP delivery.

## Phase 2: Foundational

- [X] T002 Build the ready screen, native Start button, top-right score, whole-second countdown, and bounded playfield below the readouts in `index.html`. Follow the ready and active sections of the [browser UI contract](contracts/browser-ui.md#visible-states-and-actions).

## Phase 3: User Story 1 - Pop Bubbles and Score (Priority: P1)

**Goal** Play a one-minute round with growing targets and visible scoring feedback.

**Independent Test** Open `index.html` directly with internet access disconnected. Select Start and check the initial zero score and 1:00 countdown. Click 10 distinct growing bubbles for 10 points. Check that a repeat click, a miss, and an untouched bubble's expiration each add zero points.

### Implementation for User Story 1

- [X] T003 [US1] In `index.html`, implement the in-memory round state and a shared round initializer. Wire Start to initialize the active round once, render the initial readouts, and clear any previous targets. Apply [`Round.Phase`, `Round.Start time and deadline`, `Round.Score`, and `Round.Bubbles` in data-model.md](data-model.md#round).
- [X] T004 [US1] In `index.html`, add one foreground animation-frame loop that derives the displayed countdown from the deadline, stops scoring and spawning at expiration, freezes the score, clears the playfield, and exposes the finish transition for the results UI. Apply [`Round.Phase`, `Round.Start time and deadline`, `Round.Score`, and `Round.Bubbles` in data-model.md](data-model.md#round).
- [X] T005 [US1] In `index.html`, spawn CSS-styled native bubble buttons on a recurring schedule, place each using a normalized center and its maximum size, and update growth and expiration from elapsed time. Implement [`Round.Next spawn time` and `Round.Bubbles` in data-model.md](data-model.md#round) and [`Bubble.Identity`, `Bubble.Position`, `Bubble.Born and expires times`, and `Bubble.Initial and maximum radius` in data-model.md](data-model.md#bubble).
- [X] T006 [US1] In `index.html`, handle native bubble clicks through one activation path. Check the round deadline and bubble expiration before crediting a hit, deactivate the target before changing the displayed score, and play and remove a short noninteractive pop effect. Follow [`Round.Start time and deadline` and `Round.Score` in data-model.md](data-model.md#round) and [`Bubble.Born and expires times` and `Bubble.Phase and pop time` in data-model.md](data-model.md#bubble).

**Checkpoint** Desktop players can start, pop or miss targets, observe scoring and the countdown, and reach a stopped round.

## Phase 4: User Story 2 - Finish a Round and Play Again (Priority: P2)

**Goal** Show the final score at expiration and let the player immediately start another round.

**Independent Test** Finish a round and check that the modal shows the live score at the original deadline and presents Restart. Verify a late hit leaves the score unchanged and restarting once starts a clean round at zero and 1:00. Repeat with a zero-score round and a round left in the background past expiration.

### Implementation for User Story 2

- [X] T007 [US2] In `index.html`, wire the existing finish transition to open a named native results dialog once and show the frozen final score and a focused Restart button. Handle dialog cancellation so Restart remains available. Follow the finished state in the [browser UI contract](contracts/browser-ui.md#visible-states-and-actions) and [`Round.Phase` and `Round.Score` in data-model.md](data-model.md#round).
- [X] T008 [US2] In `index.html`, reconcile the active round on `visibilitychange` when the page becomes visible. Finalize overdue rounds through the same results transition. For a still-active round, prune expired bubbles and resume the spawn cadence without replaying missed spawns. Apply [`Round.Start time and deadline`, `Round.Next spawn time`, and `Round.Bubbles` in data-model.md](data-model.md#round) and [`Bubble.Born and expires times` in data-model.md](data-model.md#bubble).
- [X] T009 [US2] In `index.html`, wire Restart to close the dialog and invoke the shared round initializer. Clear prior targets, effects, and pending frame work so old callbacks cannot affect the new round. Apply [`Round.Phase`, `Round.Start time and deadline`, `Round.Score`, and `Round.Bubbles` in data-model.md](data-model.md#round).

**Checkpoint** Players can finish and restart rounds repeatedly, including after switching away past the deadline.

## Phase 5: User Story 3 - Play on a Tablet Over the Local Network (Priority: P3)

**Goal** Make the same game playable by touch in both tablet orientations.

**Independent Test** Serve only `index.html` over the LAN with internet access disconnected. Complete and restart a touch round in portrait and landscape. Rotate mid-round and check that targets and readouts stay visible and the score and original deadline are preserved.

### Implementation for User Story 3

- [X] T010 [US3] In `index.html`, fit the game shell and results dialog to the tablet viewport in portrait and landscape using a stable small viewport height with a fallback. Size Start and Restart for touch and use the existing native click path for them and the bubble buttons. Follow the [browser UI contract](contracts/browser-ui.md) and [input decision](research.md#input-feedback-and-results) and [layout decision](research.md#responsive-playfield).
- [X] T011 [US3] In `index.html`, observe playfield size changes and remap existing bubble centers and size bounds on rotation without reinitializing the round. Apply [`Bubble.Position` and `Bubble.Initial and maximum radius` in data-model.md](data-model.md#bubble) and preserve [`Round.Start time and deadline` and `Round.Score` in data-model.md](data-model.md#round).

**Checkpoint** A single LAN-served file supports the full round and restart flow by touch in both orientations.

## Phase 6: Polish & Cross-Cutting Concerns

- [X] T012 Check `index.html` for external asset, script, and stylesheet references. Keep the finished game self-contained and ensure the countdown, score, growth, and pop feedback are visually distinct across viewport sizes.
- [X] T013 Run the [quickstart](quickstart.md) against a copy of `index.html`. Record direct-file desktop and physical-tablet LAN results, including timing, duplicate hits, zero-score results, background expiration, rotation, and consecutive restarts. Record physical tablet coverage as pending if a device is unavailable.

**Validation record**

- Desktop Chrome 158 on macOS, direct file with browser networking disabled. Ten distinct pops scored ten points. Duplicate input, misses, and an untouched expiration added zero. The foreground results appeared after 60.04 seconds with the correct score, and Restart started a clean round. The finished game also passed an accelerated recheck.
- Chrome 158 tablet emulation over local static HTTP, with external requests blocked. Touch, portrait and landscape layout, mid-round rotation, zero-score results, consecutive restarts, and simulated background expiration passed.
- Physical tablet over the LAN is pending because no physical tablet was available for this run.

## Dependencies & Execution Order

### Phase Dependencies

```text
Setup → Foundation → US1 → US2 → US3 → Polish and acceptance
```

### User Story Dependencies

- **US1** uses the game shell and supplies the active round, score, and finish transition.
- **US2** uses US1's round initializer and finish transition to present results and replay.
- **US3** adapts the completed round and replay flow to tablet touch, viewport changes, and LAN delivery.

### Within Each User Story

- **US1** T003 → T004 → T005 → T006.
- **US2** T007 → T008 → T009.
- **US3** T010 → T011.

### Parallel Opportunities

All implementation edits share `index.html`, so there are no parallel edit tasks. Acceptance checks can run on separate browser sessions once the relevant increment is ready.

| Story | Checks that can run concurrently |
| --- | --- |
| US1 | Mouse scoring, duplicate hits, and misses in one session. Visible growth and untouched expiration in another. |
| US2 | Foreground results and consecutive restarts in one session. Background expiration and zero-point results in another. |
| US3 | Portrait LAN touch play on one tablet. Landscape play and mid-round rotation on a second tablet, if available. |

## Implementation Strategy

### MVP First

Complete Setup, Foundation, and US1 to validate the desktop gameplay loop with a one-minute countdown.

### Incremental Delivery

Add US2 to complete the results and restart flow. Add US3 for tablet touch and rotation, then run the delivery checks against the single HTML file.
