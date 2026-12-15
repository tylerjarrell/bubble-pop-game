# Implementation Plan: Bubble Pop Game

**Git branch** `main` | **Spec Kit feature** `001-bubble-pop-game` | **Date** 2026-12-02 | **Spec** [spec.md](spec.md)

## Summary

Build a one-minute bubble-popping game in root-level `index.html` for desktop browsers and tablets. Render growing targets below a persistent score and countdown, process mouse and touch through one activation path, and show the final score and Restart in a native modal. The game uses a single end time per round so leaving the page temporarily cannot reset the countdown.

## Technical Context

| Area | Decision |
| --- | --- |
| Language | HTML, inline CSS, and plain JavaScript |
| Primary dependencies | Native browser controls and Web APIs. Python 3 is optional for serving the file during LAN validation. |
| Storage | In-memory state for the current round and its results |
| Testing | Browser acceptance runs from the [quickstart](quickstart.md), including a physical tablet on the LAN |
| Target platform | Current desktop and tablet browsers with native dialog support. Use iPadOS Safari or Android Chrome for the physical tablet checks. |
| Project type | Static, standalone browser game |
| Performance goals | End scoring at the 60-second deadline and present results within one second in a foreground round. Show visible pop feedback on an accepted activation. |
| Constraints | One self-contained HTML file, direct file access on desktop, plain static HTTP on the LAN, and viewport-sized play area that fits tablet portrait and landscape without scrolling |
| Scope | One player, one playfield, one results modal, and repeatable rounds |

## Constitution Check

- **Before research** — The project constitution is an unfilled template. There are no ratified principles to evaluate. The spec's delivery and gameplay requirements govern the design.
- **After design** — The proposed single-file structure, in-memory state, and validation matrix preserve the spec's constraints. No exceptions are required.

## Project Structure

### Documentation (this feature)

```text
specs/001-bubble-pop-game/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
└── contracts/
    └── browser-ui.md
```

### Source Code (repository root)

```text
index.html
```

**Structure Decision** — Keep the layout, styles, and round logic inside `index.html`. The same file can be opened directly or served as-is over HTTP.

## Phase 0 — Research

[Research](research.md) records the design choices for packaging, elapsed time, native input and modal behavior, tablet layout, and LAN testing. All planning questions are resolved. Tune the spawn cadence, bubble lifetime, and visual treatment during implementation while preserving the acceptance criteria.

## Phase 1 — Design and implementation sequence

1. Build the viewport-sized shell with the countdown, top-right score, bounded playfield, and Start control.
2. Add the in-memory round and bubble lifecycle. Keep one animation loop while the round is active. Spawn, update, and remove bubbles based on time, and synchronize when the page becomes visible. Resolve the deadline and bubble expiration before accepting a hit.
3. Add CSS bubble visuals and feedback. Score each live bubble once, then disable its hit target immediately. Keep placement within the playfield at maximum bubble size, and update placement when available space changes.
4. Wire round completion to the score modal and reuse the same round initialization for Restart. Clear old bubble elements and pending frame work between rounds.
5. Verify the full game using the [browser UI contract](contracts/browser-ui.md) and [quickstart](quickstart.md). The [data model](data-model.md) defines state transitions and invariants.
