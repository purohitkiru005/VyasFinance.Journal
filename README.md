# VYAS FINANCE Trading OS

A private, mobile-first trading journal PWA. It runs as a static website on GitHub Pages and stores journal data in the browser on the device. No account, server, API key, subscription or build step is required.

## What works in this version

- Add, edit, inspect and delete trades; long and short P&L; fees; planned risk; R multiple.
- Journal search, filters and sorting; CSV export.
- Dashboard KPIs, equity curve, strategy breakdown and recent activity.
- Monthly calendar with daily P&L and trade counts.
- Analytics by strategy, instrument, timeframe, session and direction, plus a recurring-mistake report based on losing-trade notes and plan-following records.
- Daily psychology reviews and process-goal tracking.
- Local PDF/resource and chart-reference catalogue. Resource URLs can be configured by the owner.
- JSON backup download and validated JSON restore.
- Responsive Apple-inspired glass UI, subtle motion, installable PWA and cached offline app shell.
- Premium Resources links to the VYAS FINANCE digital product page: https://superprofile.bio/vyasebook.

## Important privacy and calculation notes

All trading records, reviews, goals and library metadata are stored in this browser's `localStorage`. They are not sent to a server. The app does not provide cloud sync or multi-device access. Clearing Chrome site data, using a different browser/profile, or uninstalling/clearing app data can remove local records. Export a JSON backup regularly and keep it somewhere safe.

Trade gross P&L = (exit − entry) × quantity for Long, and (entry − exit) × quantity for Short. Quantity is the effective number of units/contracts you enter. The app deliberately does not apply an assumed lot size or contract multiplier; enter effective quantity yourself. Fees and charges are entered as a total currency amount for the complete round trip. Net P&L = gross P&L − fees. Planned risk is calculated from entry-to-stop distance × quantity when a stop is supplied. It is a price-distance estimate, not a guarantee of realised loss; slippage, gaps, instrument specifications and broker charges can change actual results.

Win rate excludes breakeven trades from its denominator. Profit factor is gross winning net P&L divided by absolute gross losing net P&L; it is undefined when there are no losses. Drawdown is measured from the running peak of cumulative net P&L starting at zero. Historical results do not predict future performance.

Chart attachments, if added, are stored as data URLs in localStorage. Large images can exhaust browser storage; keep images modest in size and maintain backups. The library is a personal catalogue, not cloud file hosting. Premium checkout, affiliate tracking, authentication, subscriptions, payment processing and cloud sync are not active.

## Publish from Android using GitHub

1. In Chrome, sign in to GitHub and create a **new public repository** (for example `vyas-finance-trading-os`). A public repository is the simplest option for GitHub Pages on the free tier.
2. Download and extract `vyas-finance-trading-os.zip` on your phone.
3. Open the repository on GitHub. Tap **Add file → Upload files**.
4. Select the *contents* of the extracted project folder (the `index.html`, `styles.css`, `app.js`, `sw.js`, `manifest.webmanifest`, `README.md`, and `assets` folder). Upload them into the repository root — do not upload an extra enclosing project folder.
5. Commit the upload to the `main` branch.
6. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then tap **Save**.
7. Wait for GitHub Pages to publish. The project URL will normally look like `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`. Open the URL in Chrome. If the page does not appear immediately, wait a minute and refresh.
8. Use the app over HTTPS. In Chrome, tap the three-dot menu and choose **Add to Home screen** or **Install app** (wording varies by Chrome version). Confirm. Launch VYAS FINANCE from the home-screen icon.

## Updating the app

Upload changed files to the same repository paths and commit. The service worker caches the app shell and may take a reload or two to activate an update. If an older version remains, close the installed app and reopen it; if needed, clear the site's cached files (this may also remove local journal data if you clear all site data, so export first).

## Configure your own resource and checkout links

Open **My Workspace → Profile & Preferences** (or App Settings) inside the app and add the URLs you own/control. Resource cards use those configured URLs. Empty links remain disabled. The app does not invent links or claim checkout/payment functionality.

## Browser support

Use a current Android Chrome version. PWA installation and offline caching require HTTPS (GitHub Pages supplies HTTPS). Some in-app browsers do not support installation. Browser storage quotas vary by device.
