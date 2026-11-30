# heraxess.com placeholder

Static "coming soon" page for heraxess.com, hosted on GitHub Pages.
No scripts, no cookies, no external fonts or requests.

Files: `index.html`, `style.css`, `favicon.svg`, `CNAME` (custom domain), `.nojekyll` (serve files as-is).

## Setup

1. **Repository.** Create a public repository on GitHub (e.g. `heraxess-site`) and upload all files from this folder, including `CNAME` and `.nojekyll`.
2. **Verify the domain** (prevents others from claiming it): Profile → Settings → Pages → *Add a verified domain* → `heraxess.com`. Add the TXT record GitHub shows at your registrar, then click *Verify*.
3. **DNS at the registrar.**

   | Type  | Name / Host | Value                     |
   |-------|-------------|---------------------------|
   | A     | @           | 185.199.108.153           |
   | A     | @           | 185.199.109.153           |
   | A     | @           | 185.199.110.153           |
   | A     | @           | 185.199.111.153           |
   | AAAA  | @           | 2606:50c0:8000::153       |
   | AAAA  | @           | 2606:50c0:8001::153       |
   | AAAA  | @           | 2606:50c0:8002::153       |
   | AAAA  | @           | 2606:50c0:8003::153       |
   | CNAME | www         | `<github-username>.github.io` |

   Remove any existing parking-page A/CNAME records for `@` and `www`.
4. **Enable Pages.** Repository → Settings → Pages → *Deploy from a branch* → `main` / `/ (root)` → Save. The custom domain field should show `heraxess.com` (from the `CNAME` file).
5. **HTTPS.** When the DNS check passes and the certificate is issued (minutes to a few hours), tick *Enforce HTTPS*.

## Check

- `https://heraxess.com` and `https://www.heraxess.com` both load (www redirects to the apex).
- `nslookup heraxess.com` returns the four 185.199.x.153 addresses.

## Later

Replace with the built Vite app from `platform_prototype` (Phase 7: GitHub Actions deploy). Keep the `CNAME` file in the published output.
