# ClassPass

A classroom pass system designed for a teacher hub, a student kiosk, and a projector-friendly queue.

## What is included now

- Teacher hub with live passes, manual returns, pass capacity controls, a hall-wide limit, attendance, and roster management.
- Roster setup by pasted names or CSV import/export.
- Student kiosk at `?view=kiosk` and a first-name-only bathroom queue at `?view=display`.
- A fully usable local demo mode; it saves only in the current browser until connected to Supabase.

## Before it is used with students

The demo is intentionally not the final secure system: browser storage cannot protect school records or synchronize devices. The next build step is connecting this interface to Supabase with teacher authentication and server-side pass rules. That makes the kiosk restricted, enables live updates, and protects schedules, history, and attendance.

## Run or publish

Open `index.html` for the demo. To publish the interface for free, push this folder to GitHub and enable GitHub Pages from the main branch.
