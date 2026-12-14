# Wahl IT Services website

Static site for [wahlitservices.com](https://wahlitservices.com), hosted on GitHub Pages. There is no build step: edit `index.html` and `styles.css` directly.

## Files

- `index.html`: the single-page site
- `styles.css`: all styles
- `assets/`: images used on the page
- `favicon.svg`: browser tab icon
- `CNAME`: custom domain for GitHub Pages
- `home/`, `about/`, `contact/`, `portfolio-1-1-1/`: redirect pages for the old Squarespace URLs, which send visitors to the matching section of the home page

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

1. In the repo, go to **Settings > Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Under **Custom domain**, confirm `wahlitservices.com` (it comes from `CNAME`).
4. Once DNS resolves, turn on **Enforce HTTPS**.

## DNS

Set these records where the domain's DNS is managed. Squarespace is the current DNS host, so check its DNS settings page before editing. DNS changes can take up to 24 hours.

| Type  | Host | Value |
|-------|------|-------|
| A     | `@`  | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| AAAA  | `@`  | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` (optional) |
| CNAME | `www` | `tomasdiazwahl.github.io` |

- Remove any default A or CNAME records for `@` and `www` that conflict with these.
- Because `CNAME` is the apex domain, GitHub redirects `www.wahlitservices.com` to `wahlitservices.com` once both records are set.
- Keep the existing MX and TXT records so email keeps working.
- Verify with `dig wahlitservices.com +noall +answer -t A`.
