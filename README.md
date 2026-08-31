# The Consult Media

Static mirror of https://miracle-falcon-742851.framer.app/, downloaded on 2026-08-31.

This is a local copy of the published Framer site's HTML, JS bundles, images, video,
and fonts, with all `framerusercontent.com` CDN references rewritten to local paths
so the site can be served and inspected offline (`python3 -m http.server`).

Third-party links left untouched (Google Fonts CDN, Google Forms, Google Maps,
social media, `framer.com` bootstrap script) since those are external services,
not site content.

## Known bugs (as of this mirror)

- **Email link mismatch**: the footer "Email" link displays `asthaasinghbuisness@gmail.com`
  but its `mailto:` href points to `asthaasinghbuisness@email.com`.
- **FAQ answers missing**: only the first FAQ question ("What services do you offer?")
  has an answer; the other six are empty.
- **Process section incomplete**: steps 2-4 have no title/description content, only
  step 1 ("Understand First") is populated.
- **Typos**: "Counsulting" -> Consulting, "Influncer Marketing" -> Influencer Marketing,
  "Opr & Supplyn Chain  Consulting" -> likely "Operations & Supply Chain Consulting".
- **Stats counters** show static "0+" in server-rendered HTML (Brands launched, Projects
  Delivered, Happy clients) — unconfirmed whether this is a working count-up animation
  that just doesn't run without JS hydration, or a real bug.

These need to be fixed in the Framer editor (this mirror is read-only/for reference).
