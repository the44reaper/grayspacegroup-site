# grayspacegroup.com

The one-page website for Gray Space Group, LLC. Plain HTML and CSS, no scripts, trackers or outside fonts.
GitHub Pages publishes it from the `docs/` folder on the `main` branch.

## Update the page

1. Edit `docs/index.html` (the text) or `docs/style.css` (the look).
2. Preview it locally: `python3 -m http.server 8411 --directory docs`, then open http://localhost:8411
3. Commit and push to `main`. GitHub Pages republishes in about a minute.

`assets/logo.png` is the full-size original logo. `docs/img/` holds the web-sized copies.
`docs/CNAME` tells GitHub Pages the site's domain. Don't remove it.

## DNS (at Name.com)

| Type  | Host | Answer |
|-------|------|--------|
| A     | @    | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| AAAA  | @    | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| CNAME | www  | the44reaper.github.io |

The MX (Google Workspace) and SPF TXT records are for email and are unrelated to the website.
