# Farm Ledger — quick guide

**One file, zero internet.** `farm-ledger.html` is the whole app: HTML, CSS, JavaScript, the spreadsheet builder and the PowerPoint builder are all inside it. Save it on a laptop, phone, or USB stick and open it in any modern browser (Chrome, Edge, Firefox, Safari, Brave). It never goes online. It opens pre-loaded with the Isinya 1-acre onion venture from your business plan.

## The basics

- **Dashboard** — big picture: income, spending, net position, harvest to date, a growth chart, and a card per production cycle.
- **Ledger** — the day-to-day record of one cycle. Every expense, harvest, other income, and field activity lives here.
- **Growth** — cycle vs cycle: every metric side by side with the change from the previous cycle (green ▲ better, red ▼ worse; spending going down counts as growth).
- **Settings** — farm profile, **App lock** (passcode), **Publish to web** (Vercel), backup/restore, reset.

## Recording new data

1. Open the cycle on the **Ledger** page (Dashboard → *Open ledger*).
2. Tap **+ New entry**.
3. Pick the entry type:
   - **Expense (money out)** — enter the amount.
   - **Harvest & sale (kg sold × price)** — enter quantity and price per kg; the amount fills itself in.
   - **Other income** — grants, hired-out equipment, anything money-in that is not a crop sale.
   - **Activity / field note** — spraying, transplanting, inspection; no money.
4. Save. The KPIs, charts, and progress bar update immediately.

## Fixing an error

Find the row in the Ledger and tap the **✎ pencil** to edit it, or **✕** to delete it. Confirm and you are done — all totals and charts recompute instantly. Cycles themselves are edited via *Edit* on the Dashboard card.

## The exports (buttons at the top of the Dashboard)

- **⇩ Spreadsheet (.xlsx)** — three sheets: Summary (farm profile, totals, cycle table), Ledger (every entry, sorted by date), and Growth (cycle-on-cycle metrics with the change column). Opens in Excel, Google Sheets, LibreOffice, and WPS. Money cells use a real accounting number format, and column widths are set per sheet so the report is readable as soon as it opens.
- **⇩ PowerPoint (.pptx)** — a 5-slide, 16:9 report: title, KPI cards, a growth bar chart per cycle, the cycle-on-cycle comparison table, and a "bottom line" closing slide. Opens in PowerPoint, Google Slides, and LibreOffice Impress.
- If a downloaded file ever misbehaves in Excel (a "repair" prompt), re-download it from the Dashboard — the current build writes both files with the full set of internal style records Excel is strict about.

## Hosting it on Vercel

The same single file runs on the web. There is a **ready-to-deploy folder** alongside this guide (`vercel-deploy/` with `index.html` + `vercel.json`) — see its `README.md` for the exact steps.

1. **Deploy (once):** go to <https://vercel.com/new>, choose **Deploy without a Git repo** (or drag the folder onto the page), and drop the `vercel-deploy` folder in. Vercel serves `index.html` at the site root automatically. (Prefer Git? Push the folder's contents to a repo and import it — defaults work, no build settings needed.)
2. **Update:** whenever your records change, open your local `farm-ledger.html`, go to **Settings → Publish to web (Vercel) → Publish snapshot**. You get `farm-ledger-hosted-<date>.html` — your current records baked into a fresh copy of the app. Replace the deployed `index.html` with it and Vercel redeploys.
3. **Visitors** see the published records the moment they open the URL. Their own edits stay in their browsers; your published data returns as the default the next time you publish.

**If renaming the file to `index.html` "breaks" it on your machine** — the file itself does not depend on its name (verified: it boots identically as `index.html`, gate, styles, KPIs and all). What actually goes wrong in practice:

- **Double extension.** With extensions hidden, renaming produces `index.html.txt` or `index.html.html`. The browser then shows plain text or an empty page. Turn on "show file extensions" and make it exactly `index.html`.
- **Wrong folder level in the repo** — `index.html` must sit at the root, not inside `public/` or similar (if it must, set Vercel's Output Directory to that folder).
- **Opening it via a stale file association** (e.g. an editor grabbing `.html`) — always test in a browser, and judge the hosted result on the Vercel URL, not on the local double-click.

## The passcode gate

**Settings → App lock** sets a passcode (default **`farm2026`** — change it before you host). It shows a lock screen before the app loads.

- Changing it here affects **this browser**.
- A passcode set at publish time is **baked into the hosted copy**, so the hosted URL asks visitors for the same passcode.
- Honest limits: this is a *privacy screen*, not real security — anyone who opens the page source can read the app's code. It stops casual visitors; it does not stop a determined one.
- **For real protection**, use Vercel's own **Password Protection** (Pro plan, one toggle per project) or put **Cloudflare Access** in front of the URL. Either verifies visitors server-side before the page is ever delivered — that's the only trustworthy gate for a static file.

## Live updates for hosted viewers — the honest answer

A static file hosted on Vercel **cannot push live updates** to people already viewing it. The file is delivered once and runs entirely in each visitor's browser; there is no server, no database, nothing to update. When you publish a new snapshot, viewers see the new data only after they **reload the page** (and if they had made their own edits, their browser keeps showing *their* version — the published data only serves as the starting point for a fresh visitor).

If "everyone with the passcode sees the same, current data" is what you actually need, that is a real backend feature, and the clean path is:

- Keep this app as the offline working copy, and
- Add a small backend later — **Supabase** or **Firebase** are the natural choices for a solo project (free tiers, a few KES of hosting): the ledger gets a real database, every device with the passcode syncs through it, and the hosted URL becomes a live view. That's a build-out, not a patch — say the word when you want it.

Until then: **re-publish + redeploy after each session's changes** is the update path for the hosted copy.

## Keeping your data safe

Your records are stored **inside this browser, on this device** (localStorage). Nothing is sent anywhere.

- Moving devices or clearing browser data? **Settings → Export backup** first; on the new device use **Import backup** to pick the .json file back up.
- The hosted copy is separate from your working copy: publishing never changes your local data.

## Tips

- Add each production cycle as its own cycle (e.g. "Cycle 3 · Dec–Mar (peak price)") so growth comparison stays meaningful.
- The price scenarios from your plan (KES 50/60/80 per kg) show up naturally: record a harvest with the rate you actually sold at, and the Growth page tells you whether this cycle beat the last.

---

*Crafted with precision by Dw33pY — [dw33py.netlify.app](https://dw33py.netlify.app)*
