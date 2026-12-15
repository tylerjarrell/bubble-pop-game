# Data Model: Bubble Pop Game

All game state lives in browser memory. The page owns at most one round, which owns its active bubbles and any brief pop effects.

## Round

| Field | Meaning and rules |
| --- | --- |
| Phase | `ready` before the first Start, `active` while accepting hits, and `finished` after expiration |
| Start time and deadline | Set when play begins. The deadline is exactly 60,000 ms after the start. |
| Score | A nonnegative integer. Starts at zero, increases by one per accepted pop, and becomes the final score when the round finishes. |
| Next spawn time | Earliest wall-clock time for the next bubble. After returning from a hidden tab, skip missed spawn opportunities. |
| Bubbles | Targets and pop effects belonging to this round. Clear the collection when the round finishes and start the next round with a fresh collection. |

- **Ready → active** — Start initializes timing and score, publishes `1:00`, and starts gameplay.
- **Active → finished** — At or beyond the deadline, finalize the score once, publish `0:00`, clear the board, and show results. The deadline check takes precedence over spawning or scoring.
- **Finished → active** — Restart closes results and initializes a new round using the same start logic.
- Display seconds are derived from the deadline, rounded up while positive and clamped to the range from 0 to 60. Visibility and size changes preserve the original deadline and accumulated score.
- Only one animation frame request may be pending for a round. Finishing or restarting invalidates obsolete frame work before it can affect the next round.

## Bubble

| Field | Meaning and rules |
| --- | --- |
| Identity | Unique within its round, with a corresponding target element |
| Position | Normalized center within the usable playfield, mapped to an inset that accommodates the maximum radius |
| Born and expires times | Define a positive active lifetime and growth progress |
| Initial and maximum radius | Positive sizes with an initial radius smaller than the maximum. Fit the maximum to the available playfield. |
| Phase and pop time | A bubble is `live` while growing. A successful activation marks it `popping` and records when the visual effect starts. |

- **Live → popping** — A target can score only while its round is active, the current time is before the round deadline, and the target has not expired. Mark it popping and disable interaction before updating the score.
- **Live → removed** — When the lifetime expires or its round finishes, remove the target without awarding a point.
- **Popping → removed** — Remove the visual at the end of its short animation or when its round finishes. A popping target never scores again.
- On geometry changes, recompute the rendered center and size bounds for existing targets using the new playfield dimensions.
