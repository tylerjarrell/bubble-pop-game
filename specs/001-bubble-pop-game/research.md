# Research: Bubble Pop Game

## Single-file delivery and local testing

- **Decision** — Put markup, CSS, and a classic inline JavaScript script in root-level `index.html`. Use CSS-drawn bubbles and system fonts. Validate the file directly on desktop and serve a copy of only that file to the tablet with a static server.
- **Rationale** — Both entry points use the same portable artifact. Hosting requires a server that can serve a static file. Python’s standard library server is sufficient for the local validation session. [Python HTTP server command-line documentation](https://docs.python.org/3/library/http.server.html#command-line-interface)
- **Alternatives considered** — A build that bundles multiple source files adds tooling for one screen. Service workers and installed-app features add deployment conditions unrelated to the requested LAN and local-file entry points.

## Round timing and animation scheduling

- **Decision** — Compute a single deadline from `Date.now() + 60000` when Start or Restart activates. Check it before accepting an activation or spawning, on each foreground frame, and when `visibilitychange` reports the page visible. Use the same time basis for bubble lifetime and pop progress. Derive display seconds by rounding positive remaining time up, with a floor of zero. On return, expire overdue bubbles and resume the spawn cadence from the current time. [ECMAScript Date.now](https://tc39.es/ecma262/multipage/numbers-and-dates.html#sec-date.now) · [HTML page visibility](https://html.spec.whatwg.org/multipage/interaction.html#page-visibility) · [HTML animation frames](https://html.spec.whatwg.org/multipage/imagebitmap-and-animations.html#animation-frames)
- **Rationale** — Animations and callbacks can pause or run late while hidden. Checking the deadline on return and at input keeps rendering delays from extending scoring. Wall-clock time includes time away when the device sleeps or the browser process is suspended. This choice assumes the device clock stays reasonably stable within each one-minute round.
- **Alternatives considered** — Decrementing an interval counter couples game length to callback frequency. `performance.now()` offers monotonic time, but implementations can stop advancing during platform sleep. [WebKit sleep behavior report](https://bugs.webkit.org/show_bug.cgi?id=225610)

## Input, feedback, and results

- **Decision** — Use native buttons for Start, Restart, and bubbles. Process a single `click` activation path. Mark a live bubble popped synchronously before crediting it, and make the short residual animation noninteractive. Show results with a named native `<dialog>` using `showModal()`, focus Restart, and handle the dialog's cancel event so Restart remains available. [HTML button element](https://html.spec.whatwg.org/multipage/form-elements.html#the-button-element) · [Pointer Events click behavior](https://www.w3.org/TR/pointerevents3/#the-click-auxclick-and-contextmenu-events) · [HTML dialog element](https://html.spec.whatwg.org/multipage/interactive-elements.html#the-dialog-element)
- **Rationale** — The same activation code supports mouse and touch and can enforce one score increment per target. Native modal behavior isolates the finished game and manages focus.
- **Alternatives considered** — Separate mouse and touch handlers require event deduplication. A canvas or custom modal requires extra hit-testing or focus code.

## Responsive playfield

- **Decision** — Use a device-width viewport and two layout rows, with the score and countdown above a bounded playfield. Use a stable small viewport height (`100svh`, with a fallback) and observe playfield size changes. Recompute bubble centers from normalized coordinates and constrain them using their maximum radius. [CSS viewport-relative lengths](https://www.w3.org/TR/css-values-4/#viewport-relative-lengths) · [Resize Observer](https://drafts.csswg.org/resize-observer/#intro)
- **Rationale** — The layout keeps readouts clear of targets, fits with tablet browser chrome visible, and lets rotation change geometry without resetting round state.
- **Alternatives considered** — A fixed-size board can clip in landscape. Absolute page coordinates complicate preserving visible targets when the screen rotates.

## Acceptance environments

- **Decision** — Validate direct-file mouse play on desktop and local-network touch play on a physical tablet in portrait and landscape. Keep the LAN connected while removing internet access. Record the actual devices and browsers used.
- **Rationale** — A physical device verifies touch behavior, browser chrome, rotation, and connectivity together. Desktop browser emulation is useful for viewport checks. [Chrome Device Mode limitations](https://developer.chrome.com/docs/devtools/device-mode/#limitations)
- **Alternatives considered** — Browser emulation alone can provide an early layout check. A development framework or hosted environment adds dependencies outside the single-file requirement.
