# National Industries, Surat — Rate Portal

B2B aluminium rate portal with two dashboards:
- **Manufacturer** (email + password)
- **Circle** (mobile + OTP; demo OTP is 1234)

Features: live rates, margins, orders, GST invoices/quotes (PDF), credit limits, dispatch tracking, team roles, English/Hindi/Gujarati.

## Files
- `index.html` — the whole web app (single file)
- `download/index.html` — Android app download page
- `download/NationalIndustries.apk` — Android app (WebView wrapper that opens the live site, demo-signed)

## Live
- Site: https://national-industries-surat.vercel.app
- Download: https://national-industries-surat.vercel.app/download

## Notes
- Demo only: sign-in, OTP and permissions run in the browser. Production needs a server and database.
- GSTIN, address and email in Company profile are placeholders.
