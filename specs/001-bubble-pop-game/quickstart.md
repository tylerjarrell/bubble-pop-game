# Quickstart: Validate Bubble Pop Game

Run these checks once the repository contains the implemented `index.html`.

## Prerequisites

- Desktop browser and mouse.
- Physical tablet with a current browser such as iPadOS Safari or Android Chrome.
- A host and tablet on the same reachable LAN. For the LAN test, keep Wi-Fi connected while disconnecting the network's internet uplink, and turn off tablet cellular data if available.
- Python 3.7 or newer for the example static server, or an equivalent static file host.
- A stopwatch for the round timing check.

## Open the game

From the repository root, copy the game into a directory containing only the delivery file.

```sh
game_check_dir="$(mktemp -d)"
cp index.html "$game_check_dir/index.html"
printf '%s\n' "$game_check_dir/index.html"
```

1. **Desktop** — With internet access disconnected, open the printed file path directly in the browser. Verify that the address starts with `file:`.
2. **Tablet** — Set `game_host_ip` to the host's LAN IPv4 address and serve the temporary directory. On the tablet, open `http://<host-LAN-IPv4>:8000/index.html`. Perform a fresh load while the LAN is connected and internet access is disconnected.

   ```sh
   game_host_ip="192.168.1.25"  # Replace with the host's LAN IPv4 address.
   python3 -m http.server --directory "$game_check_dir" --bind "$game_host_ip" 8000
   ```

   Stop the server with Ctrl+C after the checks.

## Run the acceptance checks

Record the device, browser version, orientation, and outcome for each run. Run the core flow in all three setups.

| Setup | Input | Core flow |
| --- | --- | --- |
| Direct local file on desktop | Mouse | Start, pop, finish, restart |
| LAN tablet in portrait | Touch | Start, pop, finish, restart |
| LAN tablet in landscape | Touch | Start, pop, finish, restart |

1. Before Start, wait a few seconds. Start the round and the stopwatch together. Verify score `0` at the top right and a visible countdown beginning at `1:00`.
2. Watch a bubble grow, then pop 10 distinct bubbles. Verify visible pop feedback and a score of `10`. For one of those 10 pops, choose an isolated bubble and immediately repeat the activation during its pop effect and activate empty space. Confirm both attempts add zero points. Let an untouched bubble expire and verify it adds zero points.
3. Keep the game visible. Verify that scoring ends at 60 seconds and the modal appears within the following second with a final score of `10` and the countdown at `0:00`. Try to activate the play area at the deadline and after results appear. Verify the final score stays unchanged.
4. Select Restart once. Confirm the modal closes, the score returns to `0`, and `1:00` appears before the countdown resumes. Check that no bubbles from the previous round carry over and that the page does not reload.

## Run the edge checks

- **Zero points** — Start a round and let it expire without popping a bubble. Expect a final score of `0`.
- **Background expiration** — Pop a bubble, record the score, and switch to another tab or app. Return after at least 60 seconds have elapsed since Start. Expect the results modal with the recorded score.
- **Rotation during play** — On the tablet, note the score and stopwatch time before rotating. Confirm the readouts, controls, and targets stay visible without scrolling, the score is preserved, and results still arrive at the original deadline.
- **Consecutive restarts** — Finish and restart twice. Confirm each new round starts at `0` and `1:00`, a hit adds one point, and a single results modal appears at the end.

Use the [browser UI contract](contracts/browser-ui.md) for expected behavior and the [data model](data-model.md) for lifecycle rules. Browser device emulation can support layout checks. Record physical tablet coverage as pending if a tablet is unavailable.
