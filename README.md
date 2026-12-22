# Swapstoc Dashboard

A public, summary-only view of the latest weekly Swapstoc NSE Stage-2 screening run.

## Privacy boundary

This repository is intentionally separate from the private `swapstoc` engine repository. Publish only the allowlisted fields in `data/latest-summary.json`.

**Never publish:** Telegram tokens/chat IDs, raw OHLCV, entry/target/stop levels, raw NSE XBRL facts or filings, financial validation details, source-document URLs, exception files, or private execution logs.

## Local preview

Open `index.html` in a browser or serve this directory with any static HTTP server.

## GitHub Pages

In repository Settings → Pages, select **GitHub Actions** as the build and deployment source. The `.github/workflows/pages.yml` workflow deploys this static site on pushes to `main`.

Expected URL: https://chaits969-hash.github.io/swapstoc-dashboard/

The dashboard displays latest report only. Historical data is not retained.
