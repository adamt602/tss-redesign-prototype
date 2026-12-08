# TSS Redesign · Clickable Prototype (COGS 187A, Group 16)

A clickable, phone-sized prototype of our Triton Student System redesign: a guided plan-to-book flow plus a status view after booking.
It's a single self-contained `index.html` (images built in), so it needs no build step.

## Put it online with GitHub Pages
1. Create a new public repository on GitHub (for example `tss-redesign-prototype`).
2. Upload `index.html`, `.nojekyll` and this `README.md` to the repository root.
3. Go to **Settings → Pages**, set **Source** to "Deploy from a branch", then choose **main** and **/ (root)**, and press **Save**.
4. After about a minute the prototype is live at `https://<your-username>.github.io/tss-redesign-prototype/`.

## What testers can do
- **Change settings**: units goal, class hours, days on campus, things they're busy with, what they're looking for, search defaults and notifications (Settings is the gear on My Plan, or Menu → Settings). Changes immediately re-flag classes that fall outside their hours.
- **Pick from a set catalog** of 10 Winter classes (CSE 100, COGS 187B, LIGN 101, MATH 18, COGS 108, PSYC 1, MUS 4, ECON 1, PHYS 2BL, CSE 110), each with one or two sections. Search, filters and prerequisite checks all work.
- **Plan and book several classes at once**: add classes, untick any to save for later, then slide to book.
- **Swap easily**: change section or replace a class from the plan, from search when two classes clash, or after booking from My Classes. A booked swap keeps the old seat until the new one is confirmed.
- **Scripted outcomes**: nearly-full sections (LIGN 101 A00, MATH 18 B00) fill up during booking and go to the waitlist. CSE 110 is locked because its prerequisite is missing. On a waitlist detail page, "Demo: simulate a seat opening" completes the waitlist flow.

## Testing tips
- Open the link on a phone for the real feel; on a laptop it shows inside a phone frame.
- **Restart test** (top-left on a laptop) resets every screen and the whole plan for the next participant.
- To start a participant on a specific screen, add its name after `#`, for example `…/#Hifi-Status`.

Screens: Hifi-Welcome, Hifi-Setup, Hifi-Setup-Windows, Hifi-Home, Hifi-Search, Hifi-Plan, Hifi-Confirm, Hifi-Done, Hifi-Status, Hifi-Detail, Hifi-Swap, Hifi-Settings, Hifi-Menu.
