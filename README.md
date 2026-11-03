# sitbite-site

Public website for SitBite (Velugma Solutions), served by GitHub Pages at https://www.sitbite.com
(`CNAME`; GoDaddy DNS has `www` → `amar-r9.github.io`).

| Page | URL | Used for |
|---|---|---|
| `index.html` | `/` | Landing page |
| `privacy/index.html` | `/privacy/` | Privacy policy URL in Google Play, App Store Connect and the app |
| `terms/index.html` | `/terms/` | Terms of use, linked from the app's sign-in screen |
| `delete-account/index.html` | `/delete-account/` | Account deletion URL in Google Play's Data safety form |
| `404.html` | any missing page | |

Plain HTML and one stylesheet (`style.css`, light and dark), no build step, no cookies, no analytics.
Edit, commit, push; Pages republishes in about a minute. Header and footer are repeated in each page,
so change them everywhere. Links are relative, except in `404.html`.

The privacy policy and terms must match what the API and app really do (checklist in
`sitbite-api/docs/privacy-policy.md`). When either changes in a way that matters, update its effective
date and tell users in the app. Landing-page claims must stay true too (no medical claims).
