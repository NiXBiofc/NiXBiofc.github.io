# NiXBi Project Site

A static, responsive portfolio for the independent NiXBi project team. English is the default language; the RU/EN button switches the whole site between English and Russian. No build tools are required.

## Pages
- `index.html` — team introduction and expandable project directory
- `launcher.html` — NIXBI Launcher overview, screenshot carousel, and add-ons
- `nixbi-menu.html` — NIXBI Hub extension and its Menu workspace
- `extension-studio.html` — internal developer tool for official `.nixbi` packages
- `nixbi-community.html` — public builder for open ZIP and planned encrypted Community packages
- `gmail-integration.html`, `youtube-downloader.html` — optional Launcher integrations (NIXBI Downloader uses the legacy page filename)
- `giftspokupbot.html` — Gifts Pokup Bot overview
- `privacy.html`, `terms.html` — policy and terms
- `styles.css`, `site.js` — site design and interactions

## NIXBI package tools
- NIXBI Extension Studio is the internal developer-only evolution of the Package Builder. It validates projects and builds official `.nixbi` releases; publisher signing remains disabled until the protected signer, developer-entitlement service, and trust anchor are connected. Dev is a release category, not a separate `.nixbi.dev` suffix.
- NIXBI Community is the public creator tool. It builds open ZIP packages and is planned to support a separate encrypted Community package format; its final suffix and key model require a dedicated specification.

## Add any number of launcher screenshots
Put image files in `assets/launcher/` and list them in `assets/launcher/screenshots.json`. There is no fixed limit and filenames can be anything, including `settings-final.webp` or `hub-settings-2026.png`. Each item needs a `src`; `alt` and `caption` are optional. If `caption` is omitted, no caption is shown. Missing or invalid files are ignored, with no placeholder cards displayed.

Example entry: `{ "src": "assets/launcher/settings-final.webp", "alt": "Launcher settings screen" }`. Add as many entries to the `screenshots` array as you want.

## Publish to GitHub Pages
Upload the contents of this folder to the root of `NiXBiofc/NiXBiofc.github.io`, commit the changes, and ensure Settings → Pages publishes from `main` and `/(root)`.

Review `privacy.html` against the actual released app and its OAuth scopes before submitting Google OAuth verification. Never commit client secrets, user tokens, or private account configuration.
