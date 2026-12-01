# PW6 Enhancement Roadmap

Target device: Kindle Paperwhite 6 (12th generation), firmware 5.18.3.
Base: the working upstream Vala/GTK2/WebKitGTK application. All work stays on `pw6-enhanced`; `main` remains unchanged.

## Principles

- Keep Anki's own backend and scheduler authoritative. Do not reimplement SM-2 or FSRS.
- Preserve the existing working installation and collection format.
- Prefer Kindle OS 5.x / legacy WebKitGTK-compatible APIs and conservative JavaScript.
- Avoid frequent screen flashes and unnecessary redraws.
- Back up the collection before any device testing.

## Work plan

| Area | Planned work | Status |
|---|---|---|
| Card scrolling | Persistent 1×–5× speed preference; accelerated vertical touch swipes and wheel scrolling | Initial implementation committed; needs device testing |
| Review controls | Undo using the Anki backend, suspend, retain bury | Implemented in Vala using Anki collection/scheduler RPCs; needs build/device validation |
| Review information | Queue counters and active-queue emphasis; preserve backend-derived intervals | Existing counters retained; improvements not started |
| Card rendering | Improve responsive media sizing, horizontal overflow protection, code wrapping and preserve note CSS | Initial compatibility CSS committed; advanced MathJax work pending |
| Long-card navigation | Page indicator and deliberate horizontal-flick page steps (~85% viewport) | Initial implementation committed; needs touch testing |
| Focus timer | Optional 20-second countdown while viewing the question; never auto-reveals | Initial text countdown + setting committed; needs device validation |
| E-ink behaviour | Manual full refresh button invokes Kindle `eips -f`; no automatic full refreshes | Initial implementation committed; verify command on device |
| Sync and data safety | Background sync, media-download opt-in, retain Anki-managed database lifecycle | Media-download opt-in added; sync already runs off GTK thread. No direct SQLite/WAL manipulation added because the Anki backend owns the database lifecycle |

## Scrolling implementation notes

The initial implementation adds a `General.scroll_speed` preference (default 2.0, range 1.0–5.0) in Settings. The review WebView applies the multiplier to one-finger vertical touch movement and intercepted vertical scroll-wheel events. It intentionally leaves taps and predominantly horizontal gestures alone.

This is a first implementation, not yet validated on a physical Paperwhite. Confirm on-device that touch events are delivered by the firmware's WebKitGTK build, that scrolling direction feels natural, and that links / card interactions remain usable. If the firmware does not dispatch DOM touch events, replace or supplement this path with a native GTK gesture implementation.

## Validation checklist

- Build the armhf package using the project's existing toolchain.
- Install only the enhanced build alongside a backed-up collection.
- Verify default 2× scroll speed and persistence after restarting.
- Verify 1× and 5× endpoints, long cards, both question and answer sides, and no unwanted horizontal movement.
- Verify answer grading, bury, sync, and media remain unchanged.
- Do not merge into `main` until device testing and a collection backup/restore check are complete.
