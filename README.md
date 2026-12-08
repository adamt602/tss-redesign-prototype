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
- **Pick from a set catalog** of 18 Winter classes with 1–3 sections each, taught by different professors. Search (by class, topic or professor), filters, sorting (best match, top-rated prof, most seats, earliest) and prerequisite checks all work.
- **Professor reviews**: every section shows its professor's star rating. Tap the professor for a full review panel with the rating breakdown, % who would take again, difficulty, average grade, tags and recent reviews. Many classes are taught by several professors with different ratings, and each class card has a **Compare professors** list. Tapping a professor picks their section. Examples: CSE 100 (Whitfield 4.6, Liu 4.0, Garcia 3.1), CHEM 6A (Wong 4.4 vs Mendez 3.0), MATH 18 (Nair 4.7 vs Hall 2.7), PSYC 1 (Cho 4.5 vs Koenig 3.2), COGS 187B, LIGN 101, MUS 4, COGS 108, BILD 1, MATH 20C, ECON 1 and CSE 101. Some sections trade off a great professor against open seats (for example CSE 101: full with a 3.3 professor, or open with a 2.7 one).
- **Full classes and waitlists**: full sections show how many people are waiting. Testers can join the waitlist, see their position and odds, and keep a backup. COGS 120 is completely full, and VIS 60, POLI 10, MATH 20C, ECON 1, CSE 100 and PHYS 2BL each have one full section.
- **Freedom to build**: several plans (New / Copy / Delete) to compare different mixes, and testers can add clashing classes ("Add both anyway") and sort it out before booking.
- **Plan and book several classes at once**: add classes, untick any to save for later, then slide to book.
- **Swap easily**: change section or replace a class from the plan, from search when two classes clash, or after booking from My Classes. A booked swap keeps the old seat until the new one is confirmed.
- **Scripted outcomes**: nearly-full sections (LIGN 101 A00, MATH 18 B00) fill up during booking and go to the waitlist. CSE 110 is locked because its prerequisite is missing. On a waitlist detail page, "Demo: simulate a seat opening" completes the waitlist flow.

## Testing tips
- Open the link on a phone for the real feel; on a laptop it shows inside a phone frame.
- **Restart test** (top-left on a laptop) resets every screen and the whole plan for the next participant.
- To start a participant on a specific screen, add its name after `#`, for example `…/#Hifi-Status`.

Screens: Hifi-Welcome, Hifi-Setup, Hifi-Setup-Windows, Hifi-Home, Hifi-Search, Hifi-Plan, Hifi-Confirm, Hifi-Done, Hifi-Status, Hifi-Detail, Hifi-Swap, Hifi-Settings, Hifi-Menu.
