# Boston Drumming Co. — handoff

**Update (Dec 10, 2026, later):** the home page (`index.html`) is now a notebook-style practice log (clips, journey, tempo log, 40 rudiments); content (clips, tempo log, rudiments, text) lives in `content.json` and is edited from the private-ish page `/admin.html` (GitHub token needed, saved only in the owner's browser). The full lessons + booking page is kept in `lessons-archive.html` (noindex); to bring lessons back, copy it over `index.html` and bump the version. Design context: `PRODUCT.md`; design skill: `.claude/skills/impeccable/`.

**Lessons state before that change:** Online drumline lessons (snare, tenors, bass, cymbals) over Zoom / FaceTime, booked and paid at **https://bostondrumming.com**. In-person lessons in Chicagoland are switched off for now ("coming soon" + waitlist).

## Where everything lives

| Piece | Where | Notes |
|---|---|---|
| Website | This repo, `index.html` (one file: layout + booking form + script) | Tailwind CSS built to `assets/site.css` (`npm run build:css`) |
| Hosting | GitHub Pages from `main` | `CNAME` = bostondrumming.com. Old github.io address forwards here |
| Domain | Cloudflare (bostondrumming.com) | 4 A records to GitHub Pages + `www` CNAME to `hihiimheres.github.io`, all **DNS only** (grey cloud). Auto-renew on |
| Booking emails | Formspree (`CONFIG.formEndpoint`) | Every request and waitlist sign-up arrives by email |
| Booking list | Google Sheet **"Boston Drumming bookings"** in the owner's Drive | Tabs: `Requests` (one row per request) and `Emails` (email wording) |
| Booking script | Google Apps Script attached to that Sheet (file `Untitled.gs`) | Copy of the code: `google-sheet/Code.gs` (+ `SETUP.md`). Web app address = `CONFIG.sheetEndpoint` |
| Calendar | Owner's main Google Calendar | Confirmed lessons: green = in person, blue = video call |
| Payments | Stripe account "Boston drumming" (live) | Payment Links, no code on our side |
| Brand assets | `brand/` | Logos, social templates, intro/outro videos, QR flyer (`brand/flyer/`) |

## How a booking works

1. Student books on the site (4 steps: format, length, date/time, details). Request goes to **Formspree** (email) and the **Sheet** (new row, Status `New`).
2. Online payment: student is sent to the matching **Stripe** link; after paying they come back to `?paid=1` (plans: `?paid=1&plan=1`), which shows a thank-you banner.
3. Owner changes **Status** in the Sheet (one row at a time):
   - `Confirmed` → calendar event + confirmation email (flexible-time requests need **Final time** first, e.g. `6pm`)
   - `Declined` → polite email · `Cancelled` → event removed + email (only if it was confirmed) · `Contacted` → note only
   - Day before each confirmed lesson (~5 PM): automatic reminder email (weekly plans: every week)
4. A student who edits after sending creates a new row; the old one becomes `Replaced`.

## Current settings

- **Prices** (`formats` in `index.html`): online 30/60/90 min = $20 / $30 / $40. Weekly plans (4 lessons/mo, ~10% off) = $72 / $108 / $144 per month. In-person (off): 60 / 90 min = $40 / $55.
- **Hours** (`HOURS`): weekdays 5–9 PM, weekends 9 AM–8 PM; booking from tomorrow on.
- **In person**: `CONFIG.inPersonEnabled: false`. Travel rules kept for later: free ≤10 driving miles, $1/mile after, 15 miles max.
- **Stripe**: 6 active links (3 lessons, 3 plans), all returning to bostondrumming.com. Turned off: 12 in-person links (message: "coming soon") and 38 old-price links (message: "prices updated"). Existing subscribers keep the price they signed up at.
- **Site version**: `2026-11-20.1` (shown at the bottom of the booking box).

## Making common changes

- **Publish any site change**: edit `index.html`, bump the `site-version` meta + `?v=` on the stylesheet + `version.txt` (same value), `npm run build:css` if classes changed, merge to `main`. Open pages refresh themselves.
- **Change prices**: new Stripe Prices on the same products → new Payment Links (same redirect/metadata) → update `CONFIG.paymentLinks` (and `travelFeeLinks`), `formats`, the JSON-LD offers and "From $…" text → turn off the old links.
- **Turn in-person back on**: set `CONFIG.inPersonEnabled: true` and re-activate the 12 in-person Stripe links (their redirects still point at the old github.io address, which forwards; update them to bostondrumming.com).
- **Email wording / signature**: edit the Sheet's **Emails** tab (`{first}`, `{when}`, `{time}`, `{lesson}`, `{where}`, `{price}`, `{booking}`, `{lessonRef}`, `{site}`). No code needed.
- **Booking script code**: edit `google-sheet/Code.gs`, then either paste it into the Sheet's Apps Script (keep `spreadsheetId` set to the Sheet's ID) and Save, or upload it with the Apps Script API using a short-lived token. Saving is enough for the Status trigger and reminders; only changes to `doPost` need **Deploy → Manage deployments → New version**.
- **Flyer**: change `URL` / `PRICE_LINE` in `brand/flyer/build_flyer.py`, run it, then `node brand/flyer/render_flyer.js`.

## Testing (important)

Never let automated tests reach the live services. In Playwright, mock **`https://formspree.io/**`** and **`https://script.google.com/**`** on every page. One early test run forgot the second and put 12 fake "Alex Rivera" rows in the real Sheet (removed Dec 10).

## Open items

1. **Email signature link**: the live booking script still has the old github.io `siteUrl` (forwards fine). The repo copy is updated; it goes live the next time the script is pasted or uploaded. The backup Doc "Booking script (copy all into Apps Script)" in Drive is an older version than `google-sheet/Code.gs`.
2. **Test row**: the owner's own "Test Test" row is still in the Sheet; delete when convenient.
3. **Marketing**: put bostondrumming.com in Instagram/TikTok bios; set up Google Business Profile (service-area, online); send the band-director emails; post flyers (`brand/flyer/`, print at 100%).
4. **Reviews**: approved reviews go in the `REVIEWS` array in `index.html` (empty so far). Review link: `bostondrumming.com/?review`.
5. **Claude environment**: the "Chicago-drumline-prep" cloud environment still holds an expired Apps Script API token (network secret for `script.googleapis.com`); it can be deleted in settings.

## Related pages (private to the owner)

- 30-day content calendar: https://claude.ai/artifact/TNwRVpsGAgvmjRQECa9ymv
- 30-day snare practice plan (with notation): https://claude.ai/artifact/3gNqtGd4gX67HEuVrsdVoK
