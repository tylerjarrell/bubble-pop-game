# Browser UI Contract: Bubble Pop Game

## Entry points

| Entry point | Expected behavior |
| --- | --- |
| Desktop opens the single `index.html` file | Start screen loads and the full round and restart flow work with a mouse. |
| Tablet opens `/index.html` from a reachable LAN host | The same file loads and the full round and restart flow work by touch with internet access disconnected. |

The page uses only the delivered file. The host serves it as ordinary static HTML.

## Visible states and actions

| State | Visible elements | Accepted actions and outcomes |
| --- | --- | --- |
| Ready | Start control and space for score and countdown | Selecting Start begins play at score `0` and time `1:00`. |
| Active | Score at the top right, countdown in whole seconds, targets below the readouts | One click or tap on a live target before expiration starts the pop effect and adds one point. Empty-space and repeated input on the same target add zero points. Missed bubbles grow and disappear. |
| Finished | Countdown at `0:00` and a named modal showing the final score and Restart | Restart closes the modal and starts a fresh round with zero points and the full minute. The finished playfield cannot accept input. |

- An activation at or after the 60-second deadline earns zero points. In the foreground, the modal is visible within one second after that deadline. If the page is hidden when time expires, the modal appears when the player returns.
- Portrait and landscape keep the playfield, readouts, and controls visible without scrolling. Rotation during a round preserves the score and deadline.
- Start and Restart are native button controls. The results modal opens with focus on Restart and stays available until the player restarts.
