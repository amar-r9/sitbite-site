# sitbite-site

Public website for SitBite (Velugma Solutions), served by GitHub Pages at https://www.sitbite.com.

| Page | URL | Used for |
|---|---|---|
| `index.html` | `/` | Home |
| `privacy/index.html` | `/privacy/` | Privacy policy URL in Google Play and App Store Connect, and in the app |
| `delete-account/index.html` | `/delete-account/` | Account deletion URL in Google Play's Data safety form |

Plain HTML and one stylesheet; no build step. Edit, commit, push, and Pages republishes in about a minute.

The privacy policy must match what the API and app really do (see `sitbite-api/docs/privacy-policy.md`
for the checklist). When it changes in a way that matters, update the effective date and tell users
in the app.
