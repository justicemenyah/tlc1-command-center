# TLC1 / QYY7 Command Center (Tampermonkey)

Created by **Justice Menyah (jmenyah)** — TLC1 / QYY7.

## Install (first time)
1. Install the **Tampermonkey** extension in Chrome or Edge.
2. Open this link: **https://raw.githubusercontent.com/justicemenyah/tlc1-command-center/main/TLC1_QYY7_Command_Center.user.js**
3. Tampermonkey opens an install screen → click **Install**.
4. Open FCLM → Process Path Rollup. The bar appears at the top; **▾ Dashboard** opens the full dashboard.

> Turn OFF these old scripts in Tampermonkey (they are now built in): FCLM Intradays, FCLM Highlighter,
> Convert 24h to 12h, OB FCLM Report, Rodeo CPT Monitor, TLC1 Inbound Hub Data Bridge, FCLM Roster Dashboard,
> Employee Time Details - Hide Rows, Who edited?, FCLM Process Path Review, FCLM Job Level, Tot Batch Submission Tool.

## Updates
When a new version is uploaded, a green **⬆ Update available vX.Y.Z** button shows in the dashboard header and
in the FCLM bar. Click it → Tampermonkey shows **Update** → click it → reload the page.
Tampermonkey also checks by itself about once a day.

## For the owner — release steps
1. Get the new version file (always named `TLC1_QYY7_Command_Center.user.js`).
2. Check the `@version` number at the top is higher than the last one.
3. Test it in your own Tampermonkey for one shift.
4. GitHub → **Add file → Upload files** → drop the file (same name, it replaces the old one) → **Commit changes**.
5. Everyone sees "⬆ Update available" within 6 hours.
