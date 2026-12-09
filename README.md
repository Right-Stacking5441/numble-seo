# numble-seo

Support files for numble.game (a Replit deployment, no repo of its own): the 9 Dec 2026 SEO and schema release patch, its share images, and the IndexNow ping workflow.

- `numble-seo-2026-12-09.patch`: text changes for `artifacts/numble` (apply from the app root with `patch -p1`).
- `og/unlimited.png`, `og/privacy.png`, `opengraph.jpg`: 1200x630 share images with Hurrell Capital creator and copyright metadata. See `SHA256SUMS`.
- `.github/workflows/indexnow.yml`: pings IndexNow for changed pages every 6 hours and on demand.
