# Changelog

## 2.11.0

- Content v2.24: five new dossiers, all install-tested on 2026-12-03 along the official install path (`setup_*` fields set from that test): Linkwarden (Files, AGPL-3.0-only), Weasis (Medical, EPL-2.0 OR Apache-2.0), YourPHR (Medical, GPL-3.0-only), Grocy (Home, MIT) and AdGuard Home (Server, GPL-3.0-only); 48 dossiers in 11 categories. SPDX ids were set from each project's LICENSE file; where no "or later" grant was found, `-only` is used.
- New category Medical with colour `#1f9fd8` (Weasis, YourPHR).
- Category Smart Home renamed to Home (colour `#ffc531` and Lucide icon `house` unchanged); Frigate, Home Assistant and openHAB moved with it. Earlier entries in this file keep the old name.
- Icons for Weasis, YourPHR and Grocy (official files, byte-identical; cleared in `assets/ASSETS.md`). Linkwarden and AdGuard Home keep the letter tile: their terms do not allow the logo for this use.
- Code Fireworks tiles (variant B1, snapshot 2026-12-03, caption "As of Dec 2026") for Linkwarden, Weasis, YourPHR, Grocy and AdGuard Home.

## 2.10.0

- Content v2.23: seven new dossiers, all install-tested on 2026-11-25 along the official install path (`setup_*` fields set from that test): Kopia (Server, Apache-2.0), Backrest (Server, GPL-3.0-only), Vikunja (Office, AGPL-3.0-or-later), OpenCloud (Files, Apache-2.0), PhotoPrism (Media, AGPL-3.0-only with trademark terms under section 7), Bitwarden clients (Passwords, GPL-3.0-only; commercial modules under the source-available Bitwarden License are noted) and Frigate (Smart Home, MIT); 43 dossiers in 10 categories.
- Works with: Backrest lists restic (`role: Web UI for restic`) and Bitwarden clients list Vaultwarden (`role: Client apps`); the build adds the reverse links. restic gets `role: Backup program`, Vaultwarden `role: Vault server`.
- Icons for Kopia, Backrest, Vikunja, OpenCloud and PhotoPrism (official files, byte-identical; cleared in `assets/ASSETS.md`). Bitwarden clients and Frigate keep the letter tile: their trademark terms do not allow the logo for this use.
- Code Fireworks tiles (variant B1, snapshot 2026-11-25, caption "As of Nov 2026") for all seven.

## 2.9.4

- Dossier kicker: the search magnifier next to the category is removed. The catalog search field itself is unchanged, as is the `#search` focus hook (still used by the 404 page and direct links).
- The kicker line (`Catalog · Category`, and the same pattern on About, Funders, Omakase, New Entries and 404) uses `display: flex` and `align-items: center`, so the category icon and name sit on the same axis as the Catalog text. The middot is a span with `gap: 0.7em` (one monospaced space, including letter-spacing) so the separator spacing stays the same now that flex would otherwise collapse the spaces.

## 2.9.3

- Content v2.22: "Works with" card on dossier pages (Designer spec v1). New optional front-matter fields `works_with` (list of catalog slugs) and `role` (short English phrase, max 24 characters). The build adds the reverse link, sorts entries by name and renders the card only when there is at least one entry; unknown slugs, self-links and longer roles stop the build. Without `role`, the row shows the target's Type text. The card sits below the facts, both in a new `.side` wrapper (on every dossier, so below 1280px the facts come before the text on all dossiers, with or without a card); framed like the facts with a top border in the page's category colour; each row links to the other dossier with its logo as a 40px tile (letter tile in the target's category colour), name and role. Below 1280px the facts and card move above the text; below 600px the card uses smaller sizes. Amperfy lists Navidrome (`role: iOS client`); Navidrome gets the reverse link (`role: Music server`). Both fields documented in `projects/README.md` and `TEMPLATE.md`.
- `assets/ASSETS.md`: the Amperfy screenshot row notes the crop (transparent shadow border removed); `cf-open-webui` now sorts before `cf-openhab`.

## 2.9.2

- Content v2.21: Code Fireworks tiles (variant B1) for Amperfy, Ollama, Open WebUI, Audiobookshelf, Pi-hole and Actual Budget (all 36 dossiers). Official screenshots added for Amperfy, Ollama, Audiobookshelf and Actual Budget (cleared in `assets/ASSETS.md`).
- Amperfy moves from Media to Mobile.
- Navidrome notes: cross-link to Amperfy as a Subsonic-API client (tested in our own use, November 2026).

## 2.9.1

- Card width: the card track stays one quarter of the full catalog width. `--n` follows the section's span, not the card count, so leftover cards sit on the left at standard width instead of stretching. On the catalog, small categories still share a row; when a filter or search leaves a single category, its section goes to `span-4` with `--n:4` (before, only the span was raised and a lone card stretched). New Entries day sections are `span-4` and always `--n:4`, also for a day with one entry (`build.py` no longer uses `min(count, 4)`, `site.js` no longer rewrites `--n`). Below 1280px the fixed 3/2/1 columns are unchanged.
- Sidebar: new group Selections between Categories and About with New Entries and Omakase (moved out of the About list; footer links unchanged). Monochrome icons in the nav colour, no category colours: Lucide `calendar-plus` (ISC, unmodified, `currentColor`; listed in `assets/ASSETS.md`) for New Entries, the お任せ mark for Omakase. Entry style follows the category list; the active page is marked with `.on` in the nav colour (no `--c`). On mobile (max-width 640px) the group is a chip row like the categories, with matching spacing before the About label.

## 2.9.0

- Content v2.20: new dossiers Ollama (AI, MIT), Open WebUI (AI, source-available `LicenseRef-OpenWebUI`), Pi-hole (Server, EUPL-1.2), Audiobookshelf (Media, GPL-3.0-only), Actual Budget (new category Finances, MIT); 36 dossiers in 10 categories. No setup tests yet (`setup_*` fields omitted until the install tests are done).
- New page New Entries (`new-entries.html`): dossiers added in the last 7 days, newest first, grouped by date; linked first in the About list of the sidebar and in the footer, and listed in `sitemap.xml`. New optional front-matter field `added` (`YYYY-MM-DD`), shown as "Added" in the dossier facts; set on Amperfy (2026-11-08) and the five new dossiers, not on the launch set. The build-time window is the no-JS fallback; `site.js` hides cards whose `data-added` is more than 7 days before the visitor's date, so the page does not go stale between builds.
- Lucide icon `wallet` for Finances. Category colours pinned by name (`CAT_COLOR` in `build.py`; the build stops when a category has no colour) instead of by alphabetical position, so existing categories keep their tones; Finances uses `#c45cff`.
- Icons for Ollama, Open WebUI, Audiobookshelf and Actual Budget added to `assets/ASSETS.md` (official files, unmodified). Pi-hole keeps the letter tile: its brand guidelines do not allow the logo for this use.
- Issue form "Report an error" for problems on the website or mistakes in catalog information; Suggest a project and Report it on GitHub now open the matching forms.

## 2.8.3

- FreeMind icon on the Omakase desktop course (external link; no catalog dossier).

## 2.8.2

- Omakase desktop course: FreeMind (bespoke FreeMind CE build) added as an external link after Syncthing.

## 2.8.1

- Google Search Console verification meta tag in the home page `<head>`, emitted by `build.py`.

## 2.8.0

- Content v2.19: new dossier Amperfy under Media (GPL-3.0-or-later; iOS/iPadOS/macOS client for Ampache and Subsonic servers; free on the App Store; no setup test, the app needs OS 26); 31 dossiers. App icon added to `assets/ASSETS.md`.

## 2.7.0

- SEO groundwork: canonical link, `sitemap.xml`, custom `404.html` (absolute URLs, noindex), JSON-LD (`WebSite`/`ItemList` on home; `BreadcrumbList`/`SoftwareApplication` on dossiers).
- Screenshot `<img>` tags get width/height from the file at build time (no layout shift).
- Fonts: variable TTFs subset to WOFF2 (Latin + Latin-1 + · – — … ‘’“” ● ○ ◐ ← → ↗); TTFs kept as sources, not copied to the site output; preload Inter, Bricolage Grotesque and JetBrains Mono. OFL.txt kept. Japanese お任せ still uses the system fallback. JetBrains Mono includes the card `→`/`←` arrows so they do not fall back.
- Code Fireworks tiles: 500×500 WebP (q=90, Lanczos from 560 PNG); PNGs kept as sources. Logo SVGs untouched.
- Internal links: brand/Catalog point to `./` or `../`; dossiers add "More in <Category>" when the category has other projects.

## 2.6.0

- Category headers and sidebar: Lucide icons (ISC) replace the category numbers. Mapping: AI sparkles, Files folder, Media clapperboard, Mobile smartphone, Office file-text, Passwords key-round, Server server, Smart Home house, Utilities wrench. Credit on the About page; license text in `LICENSE-lucide.txt`.
- Dossier breadcrumb: category number replaced with the same Lucide icon (14 px) before the category name.
- Sidebar: count uses `.nc` so `margin-left: auto` no longer pushes the Lucide icon away from the label.
- Category header titles no longer shrink or wrap when a filtered category is alone in its row (e.g. `?q=immich`): `white-space: nowrap` on the title, and a sole visible category expands to the full row.

## 2.5.0

- Compact homepage header: stat tiles removed; hero right column is intro + search only; filter pills sit on one row below the thick divider (thin separators between License / Runs as / For), with Reset filters on its own right-aligned line.

## 2.4.2

- Content v2.18: ONLYOFFICE Code Fireworks tile re-rendered from the combined history of `sdkjs`, `web-apps` and `server` (DocumentServer is a submodule shell); ASSETS.md source updated.

## 2.4.1

- Category headers: number, title and entry count share one baseline; the count is right-aligned on the title row.

## 2.4.0

- Catalog search: client-side text search (`data-search` on each card). Combines with License / Runs as / For; mirrors the query to `?q=` via `replaceState`; Reset and Esc clear it; `/` focuses the field. Empty state: "No projects match your search and filters."
- Search field sits between the hero intro and the stat tiles in the DOM (own `hidden`, cleared by JS). On viewports ≤1279 px it stays there; from 1280 px CSS order places it above the filter pills.
- Dossier pages: ~14 px magnifier in ink (`var(--ink)`) links to `index.html#search` (`aria-label="Search the catalog"`) and focuses the field on load.

## 2.3.14

- Content v2.17: Code Fireworks renders for Nextcloud and Organic Maps (all 30 dossiers).
- Code Fireworks tile breakpoint: hide only below 1280 px (`max-width: 1279px`), so the tile stays visible at exactly 1280 px.

## 2.3.13

- Dossier pages: optional Code Fireworks tile (variant B1) in the header when `fireworks_image` and `fireworks_date` (YYYY-MM) are set. Dark `#111` tile (~270 px), always the same in light and dark mode; caption "As of …" plus a link to https://x.com/code_fireworks. Hidden below 1280 px so the intro does not shift. Dossiers without the fields are unchanged.
- Content v2.16: Code Fireworks renders for 28 dossiers.

## 2.3.12

- Content v2.15 (supersedes v2.14): Jitsi Meet getting-started path hands-on checked (docker-jitsi-meet `stable-11248-3`); dossier adds `setup_steps: 6`, `setup_clarity: 3`, `setup_tested: 2026-11-06`, concrete Compose v2 steps, and notes what was and was not verified.

## 2.3.11

- Content v2.12: optional `demo` / `demo_note` front-matter fields; dossier facts show a "Try the online demo" link (and optional note) for CryptPad, Forgejo, Home Assistant, Immich, Jellyfin, Jitsi Meet, mailcow, Navidrome, Nextcloud, openHAB, Paperless-ngx, Uptime Kuma and YunoHost.
- Content v2.13: Jitsi Meet icon replaced with the official blue Android app icon (PNG); the pale favicon SVG is removed.

## 2.3.10

- Home page: packed category rows keep equal card heights (category stretches, cards `height:100%`, footer pinned with `margin-top:auto`). Card footer always shows the hostname on its own line, then audience level left and `repo →` right (no mid-footer wrap).

## 2.3.9

- Content v2.11: new dossier Jitsi Meet under Office (Apache-2.0; self-hostable; meet.jit.si login note); 30 dossiers.

## 2.3.8

- Open Graph / Twitter Card meta tags on every page (`og:image` points at `assets/social-preview.png`, 1280×640).

## 2.3.7

- Content v2.10: category Cloud/Files renamed to Files (anchor `#files`, still second).

## 2.3.6

- Content v2.9: Organic Maps (from Utilities) and Grayjay (from Media) move to Mobile; the "Not found" section is removed from the funders page.

## 2.3.5

- Content v2.8: Omakase page reordered (Paperless-ngx, Immich and Navidrome open the second course), Mobile text clarified (uploads only on the home network, app offline otherwise), Syncthing text corrected (a public discovery server helps peers find each other). Syncthing dossier names the discovery and relay servers.

## 2.3.4

- Content v2.7: CryptPad moves from Collaboration to Office (Office 3); the empty Collaboration category is dropped (9 categories). PeerTube is removed from the catalog (dossier, icon and ASSETS.md row deleted); 29 dossiers.

## 2.3.3

- Content v2.5: new dossier Pangolin (Server, AGPL-3.0 Community Edition; FUTO microgrant noted as funding). 30 dossiers, Server 8. No icon (Fossorial trademark terms), letter tile; ASSETS.md lists the reason.

## 2.3.2 (unreleased)

### Changed
- Omakase marker set to variant B: 2px ink frame on marked cards, the お任せ OMAKASE badge sits as a tab on the card's top edge (no longer squeezes long names), extra row gap in grids with marked cards; same badge style under the dossier title.
- Dossier facts box: new row “Omakase” (“In daily use by the curator”, linking to the Omakase page) for marked projects.
- Content v2.6: Garage moves from Cloud/Files to Server; new category Office with ONLYOFFICE and Paperless-ngx (10 categories: Cloud/Files 2, Collaboration 1, Office 2, Server 7). New anchor `#office`. Omakase: Syncthing added under Desktop (8 marked projects).

## 2.3.1 (unreleased)

### Changed
- Content v2.4: Signal moves to Mobile; the Messaging category is gone (29 projects, 9 categories). Anchor `#messaging` removed; Signal is now under `#mobile`.

### Removed
- Element dossier and icon.

## 2.3.0 (unreleased)

### Added
- Omakase marker: catalog cards of projects on the Omakase page get a black frame and an “お任せ Omakase” badge; their dossiers show the same badge under the title. The badge links to the Omakase page. The set is derived from `content/omakase.md`.

## 2.2.1 (unreleased)

### Changed
- Omakase: new course “Dessert: Mobile” with the Immich app (camera-roll backup to your own server, library on the go); the phone-app mention moved out of the home-server Immich entry.

## 2.2.0 (unreleased)

### Changed
- Content v2.2: categories merged to 10 — AI, Cloud/Files, Collaboration, Media, Messaging, Mobile, Passwords, Server, Smart Home, Utilities.
- Category anchors: `#photos` and `#video-media` → `#media`; `#keyboard` and `#mobile-app-stores` → `#mobile`; `#backup`, `#email`, `#monitoring` and `#hosting-platform` → `#server`; `#maps` and `#search` → `#utilities`.
- Dossier abstracts: summary is again the short v2.1 lead; the duplicate first body paragraph is gone. Unique facts from that paragraph now open “Why it fits”.
- Getting started step lists aligned with `setup_steps` for all 21 tested projects.

## 2.1.0 (unreleased)

### Changed
- Dossier intro: summary shown as a full-width lead under the title with a category-colour bar (variant A); catalog hero and Omakase unchanged.
- Content update: fixed setup links and Getting started paths for Vaultwarden, YunoHost, Nextcloud (AIO), PeerTube (Docker), Element and Syncthing.
- Short Watch out notes for known pitfalls in the official guides of Garage, Jellyfin, ONLYOFFICE, CryptPad, Paperless-ngx and openHAB.
- "(tentative)" removed from remaining category labels in dossiers that the v2.1 package did not re-export.

### Added
- Optional dossier fields `setup_steps`, `setup_clarity` (1–5) and `setup_tested` (date). When a project was hands-on checked, the Getting started section (and the catalog card) show e.g. "7 steps · clarity 4/5"; untested projects show nothing. No minutes.
- "Watch out:" lines in dossiers render as styled callouts.
- Sidebar "Catalog" entry on every page (not only the index), linking back to the catalog. About-list entries (Omakase, About this site, Funders) get `class="on"` on their own page.
- Cache-bust query `?v=<VERSION>` also on `theme/fonts.css`.
- Funders page no longer lists supported projects per funder (PM v2.2); dossiers with `funders:` link to `#futo` / `#nlnet` / `#ngi` on the Funders page.
- Tested projects show a Setup row in the dossier fact box (below Audience), repeating e.g. "5 steps · clarity 3/5" with the check date; the same line stays under Getting started.

## 2.0.1 (unreleased)

### Fixed
- Logos no longer spill out of their tiles. Cause: browsers kept the cached 1.x stylesheet, which has no logo rules, so logos were drawn at their full file size (up to 512 px). The stylesheet and script are now loaded as `theme/style.css?v=<VERSION>` and `theme/site.js?v=<VERSION>`, with `VERSION` in `build.py` bumped per release.
- Every logo `<img>` now has explicit `width`/`height` attributes (24 px on cards, 20 px on Omakase rows, 60 px on project pages), so logos stay small even without the stylesheet. Tiles are fixed-size with `overflow: hidden` and fixed pixel logo sizes in CSS (40 px project-page logo on screens up to 600 px), with no percentage heights. Percentage heights can resolve against an SVG's intrinsic size in WebKit.

### Changed
- "Provisional" wording removed: no "provisional" label next to Categories in the sidebar, category headers show only the entry count, the hero kicker reads "An open catalog", project pages no longer mark the category as provisional, and the About text drops the sentence about provisional categories.

### Added
- Optional `icon_scale` (1–2) in dossiers to optically enlarge logos with built-in whitespace. The logo file stays unchanged. Used for ONLYOFFICE (2).

## 2.0 (unreleased)

### Added
- Card paragraphs: every entry has a 2–4 sentence summary.
- Project logos on cards and project pages where the logo license or brand guidelines allow it, with credit; letter tile otherwise. Every file is listed with source, terms and credit in `assets/ASSETS.md`, and the build accepts only files cleared there.
- Screenshots on project pages (16:10 frame, with credit, terms and source) where a reusable license is stated.
- Audience indicator (End user / Enthusiast / Expert) on cards and project pages.
- Filter bar grouped into License, Runs as and For, with "Reset filters", an empty state and a right-edge fade on scrollable rows on mobile.
- New projects: Restic, Paperless-ngx, Beszel, Uptime Kuma, ONLYOFFICE and OpenCode; new categories Backup, Monitoring and AI. The catalog now has 30 projects.
- Funding notes on project pages, linked to the Funders page.
- Funders page (FUTO, NLnet, Next Generation Internet) with each organization's mission in its own words and the listed projects it supports.
- Omakase page: a short personal selection in two courses (Desktop, Home server).
- Selection criteria on the About page; "Suggest a project" issue form.
- Markdown support for fenced code blocks, numbered steps and callouts in dossiers.

### Changed
- "hand-picked" is now "curated"; the "All projects" entry is now "Catalog".
- About page starts with "What belongs here", followed by the selection criteria.
- Getting started sections rewritten as prerequisites, steps and the official install link; Vaultwarden link points to the Using-Docker-Compose wiki page.
- US spelling throughout; compact, horizontally scrolling category chips on mobile; mobile spacing fixes (merged after 1.0, first released with 2.0).

## 1.0
- First version of the site with 24 project dossiers.
