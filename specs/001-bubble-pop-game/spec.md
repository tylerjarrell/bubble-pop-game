# Feature Specification: Bubble Pop Game

**Feature Branch** `main`

**Created** 2026-12-02

**Status** Draft

**Input** A single-file browser game with growing bubbles, mouse and tablet touch controls, a score counter, a one-minute countdown, and a results modal with a restart button.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Pop Bubbles and Score (Priority: P1)

As a player, I want to click growing bubbles and see my score increase so I can tell how many I have popped.

**Why this priority** — Popping bubbles and earning points are the main actions of the game.

**Independent Test** — Open the HTML file directly in a desktop browser, select Start, watch a bubble grow, and click it.

**Acceptance Scenarios**

1. **Given** the game has loaded, **When** the player selects Start, **Then** the round begins with a score of zero in the top-right corner and a visible countdown starting at 1:00.
2. **Given** a round is active, **When** a new bubble appears and remains untouched, **Then** it visibly grows over time and eventually disappears without awarding a point.
3. **Given** an unpopped bubble is visible during an active round, **When** the player clicks it, **Then** it disappears with a brief pop animation and the score immediately increases by one. Another click on the same bubble or a click on empty space leaves the score unchanged.

---

### User Story 2 - Finish a Round and Play Again (Priority: P2)

As a player, I want to see my final score after one minute and start another round from the results modal.

**Why this priority** — The countdown defines the challenge, and the results modal lets the player review the outcome and replay.

**Independent Test** — Play through the countdown, compare the result with the live score, and select Restart.

**Acceptance Scenarios**

1. **Given** an active round, **When** 60 seconds have elapsed, **Then** the countdown reaches 0:00, scoring and new bubbles stop, and a modal shows the final score and a Restart button. Inputs at or after the deadline leave the final score unchanged.
2. **Given** the results modal is visible, **When** the player selects Restart once, **Then** the modal closes and a fresh round begins immediately at zero points and 1:00 with no bubbles carried over from the previous round.
3. **Given** the player switches away during a round, **When** they return after its 60-second deadline, **Then** the results modal is shown on return with the final score.

---

### User Story 3 - Play on a Tablet Over the Local Network (Priority: P3)

As a tablet player, I want to open the locally hosted game in my browser and play a full round by touch.

**Why this priority** — Tablet touch play is part of the requested delivery and should support the same scoring and replay loop as desktop play.

**Independent Test** — Serve the single HTML file on the local network, open it on a tablet with internet access disconnected, and complete a round and restart by touch.

**Acceptance Scenarios**

1. **Given** the HTML file is served from a host reachable on the tablet’s local network, **When** the tablet opens the game with internet access disconnected, **Then** the game loads and the player can start, tap bubbles to score, view the results, and restart.
2. **Given** the game is open on a tablet, **When** the device is held in portrait or landscape or rotated during play, **Then** the live score, countdown, bubbles, and round controls fit on screen without scrolling, and the active round keeps its score and deadline.

### Edge Cases

- A round with no successful pops ends with a final score of zero.
- Repeated input during a pop animation earns one point total for that bubble.
- A bubble that expires before being hit awards zero points. A hit at or after the round deadline awards zero points even if a bubble is still visible.
- Rotating a tablet during gameplay preserves the active round and leaves any remaining targets within the visible play area.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001** The game MUST be delivered as one self-contained HTML file that plays when opened directly in a desktop browser or when served to a tablet browser over a local network, without internet access or additional game files.
- **FR-002** The game MUST wait for the player to select Start before beginning the first round. Every round MUST begin with a score of zero and a countdown of 1:00.
- **FR-003** New bubbles MUST appear throughout an active round. Each bubble MUST progressively grow within the visible play area and disappear without awarding points if its lifetime ends before it is popped.
- **FR-004** A mouse click or tablet tap on a live bubble MUST award exactly one point and play a brief visible pop animation before the bubble disappears. Empty-space input and repeated input on an already popped bubble MUST award zero points.
- **FR-005** The game MUST keep the current score visible in the top-right corner and show the remaining time in whole seconds throughout the round. Bubbles MUST stay clear of these readouts.
- **FR-006** A round MUST end 60 elapsed seconds after it begins, including time spent away from the game. Once the deadline is reached, the game MUST stop adding bubbles and awarding points.
- **FR-007** At the end of the round, the game MUST show 0:00 and display a modal containing the final score and a Restart button. If the game is hidden when time expires, it MUST show the modal when the player returns.
- **FR-008** Selecting Restart MUST dismiss the modal and begin a fresh 60-second round immediately with a clean play area and a score of zero.
- **FR-009** Start, bubble targets, and Restart MUST respond to mouse and touch. The play area, readouts, and controls MUST fit a tablet screen in portrait and landscape without scrolling, and rotation MUST preserve the score and round deadline.

### Key Entities *(include if feature involves data)*

- **Round** — A 60-second play session with a countdown, a current score, and a final score at expiration.
- **Bubble** — A growing target that awards one point when popped while live during an active round.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001** A player can complete and restart a round in each of three setups: a desktop opening the file directly with a mouse, a local-network tablet in portrait with touch, and a local-network tablet in landscape with touch. All three setups work with internet access disconnected.
- **SC-002** In each supported setup, popping 10 distinct bubbles yields exactly 10 points. Repeating input on a popped bubble or hitting empty space changes the score by zero.
- **SC-003** In a foreground round, results appear within one second after the 60-second deadline. A pop initiated at or after the deadline adds zero points, and the modal score equals the score at the deadline, including when it is zero.
- **SC-004** One activation of Restart returns the player to a fresh round displaying zero points and 1:00, without a page reload.
- **SC-005** In each supported setup, the player can distinguish a bubble growing before a hit from its pop animation after the hit, and can identify the current score and time remaining while playing.

## Assumptions

- Play is single-player. Scores are kept for the current round and its results only.
- The first round begins after the player selects Start. Restart begins the next round directly.
- All bubbles have equal point value and expire if missed so that the play area remains available for new targets. Exact appearance rate, growth rate, and pop styling can be tuned during implementation.
- The tablet and the host are on the same local network, and the host is already serving the HTML file.
