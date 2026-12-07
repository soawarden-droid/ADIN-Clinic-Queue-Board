# ADIN Clinic Queue Board

A waiting-room queue board for a small clinic — one HTML file, works fully offline, in **English and Dari (دری)** with proper right-to-left layout.

![ADIN Clinic Queue Board with demo patients](screenshot.png)

*Screenshot shows the built-in demo data (every demo name is clearly marked "Demo:").*

## What it does

- **Add a patient** — name, reason / visit type (checkup, dental, follow-up, vaccination, lab results, other), and priority (normal / urgent). Each patient gets an automatic ticket number (`A-001`, `A-002`, …).
- **Now serving, huge** — the current ticket number and name are displayed big enough to read across a waiting room (put it on a TV with the fullscreen button ⛶).
- **Call next** — one big button finishes the current patient and calls the next. Separate **Done** and **No-show** buttons for the current patient.
- **Urgent jumps the queue fairly** — an urgent patient goes to the front of the *waiting* list, but the patient currently being seen is never interrupted. Within each priority class it's first-come, first-served.
- **Estimated waits** — every waiting patient shows position and an estimated wait, based on an adjustable average consult time (default 10 minutes).
- **Day stats** — waiting now, seen today, no-shows, and the real average wait of patients called so far.
- **English ⇄ Dari toggle** — all labels switch, layout flips to RTL. Language and settings are remembered.
- **Demo data button** — loads 10 clearly-marked demo patients so you can see the board working before real use. `index.html?demo=1` does the same on load.
- **Fresh day, fresh queue** — the queue resets automatically on a new calendar day; language and consult-time settings carry over.

## Privacy

Patient data is stored **only in the browser's localStorage on this device**. Nothing is sent to any server — there is no server. "Clear day" erases the queue and stats. Because data lives in one browser, use one dedicated device/browser for the board, and don't enter more patient detail than the waiting room needs (a first name and ticket number is often enough).

## How to use

Open `index.html` in any modern browser — double-click it, or host the single file anywhere static. No build step, no dependencies, no internet needed after the file is on the device.

Reception flow: add each patient as they arrive → press **Call next** when the doctor is ready → **Done** or **No-show** as needed. Adjust "average consult time" once and the wait estimates follow.

## Honest status

Working single-file app, tested headless (see below). It is deliberately simple: one queue, one room, one device. It is **not** a medical record system, has no accounts/permissions, no multi-room or multi-doctor support, no printing, and no sync between devices. Wait estimates are simple arithmetic (position × average consult time), not a prediction model.

## Tests

Open `index.html?test=1` — a built-in self-test runs 16 assertions (urgent ordering, wait-estimate math, stats math, and the full add → call → urgent-jump → done → no-show flow) and prints PASS/FAIL on the page. Verified headless in Chrome with zero console errors, desktop and mobile widths.

## Built by

ADIN — [adin-company.netlify.app](https://adin-company.netlify.app)
