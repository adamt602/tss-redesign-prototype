# TSS Redesign · Clickable Prototype (COGS 187A, Group 16)

A clickable, phone-sized prototype of our Triton Student System redesign: a guided plan-to-book flow plus a status view after booking.
It's a single self-contained `index.html` (images built in), so it needs no build step.

## Put it online with GitHub Pages
1. Create a new public repository on GitHub (for example `tss-redesign-prototype`).
2. Upload `index.html`, `.nojekyll` and this `README.md` to the repository root.
3. Go to **Settings → Pages**, set **Source** to "Deploy from a branch", then choose **main** and **/ (root)**, and press **Save**.
4. After about a minute the prototype is live at `https://<your-username>.github.io/tss-redesign-prototype/`.

## Testing tips
- Open the link on a phone for the real feel; on a laptop it shows inside a phone frame.
- **Restart test** (top-left on a laptop) resets every screen for the next participant.
- To start a participant on a specific screen, add its name after `#`, for example `…/#Hifi-Status`.

Screens: Hifi-Welcome, Hifi-Setup, Hifi-Setup-Windows, Hifi-Home, Hifi-Search, Hifi-Plan, Hifi-Confirm, Hifi-Done, Hifi-Status, Hifi-Detail, Hifi-Menu.
