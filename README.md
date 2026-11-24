# aadhaarcenternearme

Static near-me site — **Aadhaar Centres Near Me — Find Nearby, Free Map**.

- Live: https://aadhaarcenternearme.pages.dev
- Cloudflare Pages project: `aadhaarcenternearme`
- Sitemap: https://aadhaarcenternearme.pages.dev/sitemap.xml

## Deploy

Static files at the repo root. Two paths:

1. `.github/workflows/deploy.yml` — on push to `main`, needs
   `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID` as repo secrets.
2. **Network bridge** — `net-deploy-queue.yml` in `digipincode-india`
   deploys this repo to the `aadhaarcenternearme` Pages project using that repo's
   secrets. Push `deploy-queue/aadhaarcenternearme.json` there to trigger it.

## Rules

- One repo per site. This repo owns only `aadhaarcenternearme`.
- Never copy another site's data or branding here.
- Keep the host in `sitemap.xml` and `robots.txt` correct.
