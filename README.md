# Xgo Abuse IP Checker — Demo — v100.0

An original Xgo demo checker — no third-party abuse-database branding, logos, or text copied.

## What's new in v100.0 — changelog grouped by milestone

### v2–v9 — Safety & honesty (TEST-NET only)
- **TEST-NET IPs only (RFC 5737).** The whole dataset was rebuilt on documentation ranges only: `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`. All real-looking IPs were removed — `8.8.8.8`, `1.1.1.1`, `45.33.32.156`, `185.220.101.5` and the rest are gone, as are real ASNs (`AS15169`, `AS13335`, `AS63949`, `AS9009`).
- **Input validation that refuses real inputs.** A real IP (`8.8.8.8`), a real domain (`example.com`) or a real ASN (`AS15169`) is now refused with a plain-English explanation instead of being checked. Only TEST-NET IPs, `.test` domains, TEST-NET subnets and documentation ASNs (`AS64496–AS64511`) are accepted.
- **“What this demo cannot do” section on screen** — no live database, no live lookup, no blocking or real reporting, and a clean result here does not mean an IP is safe.
- All “AbuseIPDB-style” wording removed.

### v10–v24 — Checker depth
- **12 demo IPs (was 10)**, balanced 4 per TEST-NET range, so each `/24` subnet check returns 4 matches: 4 High, 4 Medium, 4 Low; 213 demo reports in total.
- **Proper subnet checking.** CIDR is parsed properly (base + prefix, bitmask match) instead of a first-three-octets prefix guess; the result lists every matching demo IP with its score and the subnet's average demo score, and tapping a row shows its full result.
- **Score breakdown.** Every result now explains its score: Reports (up to 60), Categories (up to 24) and Recency (up to 16), with bars — labelled as a demo illustration, not a real reputation calculation. A “How the demo score works” card explains the same formula on screen.
- **Result timestamp** (“Checked in this demo just now”) and a fuller demo API example (JSON now includes ASN, domain, categories, first/last seen and `version: "100.0"`).

### v25–v49 — Usability
- **Bulk check (up to 5 IPs)** — one per line or comma-separated, with a per-IP result table; rows tap through to the full result.
- **Known-IPs filter + sort** — filter by IP, domain, owner or category, sort by score (high/low), reports or IP, with a “Showing X of 12” count.
- **Real copy & download.** Copy-result and Copy-API now actually copy via the clipboard (with a fallback and an honest note if the browser blocks it); Download result as JSON and Download known IPs as CSV work via Blob download. (v1.3's Copy button only showed a note.)
- **Recent checks history** — your last 8 checks in this browser (localStorage), tap one to check it again, with a Clear button.
- **Clear my demo reports + Reset demo data** buttons next to the report form.

### v50–v74 — Trust & accessibility
- **Theme now persists** (localStorage, falling back to `prefers-color-scheme`); the toggle label lives in its own span, so switching theme no longer wipes the sun icon (v1.3 set `textContent` on the whole button).
- **Accessibility:** skip link, `aria-live` on results / hints / messages, `role="alert"` on the check error, `scope="col"` table headers, `aria-label` on the theme button, `prefers-reduced-motion` support, labelled filter/sort controls.
- **Demo reports are validated too** — the report form now rejects non-TEST-NET IPs with an explanation instead of silently saving them.

### v75–v99 — Polish, layout & performance
- **Stats dashboard** — demo IPs, High count, total demo reports and most common category, updating live when a demo report is submitted.
- **375px phone layout verified by CSS check:** `@media (max-width:600px)` stacks the check bar full-width, stacks the score block, switches stats to 2 columns, shrinks cards and the score; all tables sit in `.table-wrap{overflow-x:auto}` so nothing overflows; no fixed 400–999px widths (only a fluid `max-width:960px` container).
- **Performance kept from v1.3:** Map lookup index built once, one innerHTML build + delegated listeners for tables, in-memory cached demo reports, textContent demo log (capped at 8).
- Version bumped to v100.0 everywhere (title, header, footer, API example).

### v100.0 — Consolidation
- All of the above in one file, no features removed, no price change, still single-purpose and separate — not merged with any other app. Demo data only, TEST-NET only, no live abuse database, no real reports sent, no real blocking.

## Earlier versions
- **v1.3 — Peak Performance upgrade:** Map index built once (was a linear scan), known-IPs table in one innerHTML write with a single delegated listener, user reports cached in memory, demo log via textContent, `touch-action: manipulation`, `content-visibility: auto` on below-fold cards.
- **v1.2 — 2027-spec polish:** glassy cards, tabular numbers, 44px buttons / 48px check bar, focus-visible outlines, responsive phone + desktop layout, SVG icons (no emoji), on-screen demo log with Clear.
- **v1.1:** Summary count above the recent-reports feed (shown / added by you / seeded / most common category).

**Demo data only — no live abuse database, no real reports sent, no real blocking.** Every IP, score, report and feed entry is invented example data in the file. Do not block, report or act on any entry in real life.

## What it does

- **Big check bar** — check a TEST-NET IP, `.test` domain, TEST-NET subnet (e.g. `203.0.113.0/24`) or documentation ASN (e.g. `AS64497`)
- **Abuse confidence score 0–100** with a plain-English explanation (Low / Medium / High) and a score breakdown
- **Bulk check** — up to 5 TEST-NET IPs at once
- **Report history** — number of demo reports, first/last seen, categories (hacking, spam, brute-force, phishing, malware)
- **Report an abusive IP** — a form that saves reports in the browser only (localStorage). Nothing is sent anywhere.
- **Recent reports feed** — seeded demo entries plus your local demo reports
- **Recent checks history** — last 8 checks in this browser, tap to re-check
- **Known IPs table** — 12 demo IPs, filterable and sortable, tap a row to check it
- **Demo API section** — example JSON request/response. No real API, no API key, no live lookups.
- **Copy / download** — copy a result as JSON, download a result as JSON, download known IPs as CSV
- **Dark / light mode** toggle, persisted in this browser

## Sample data (all TEST-NET, RFC 5737)

- `203.0.113.12` — 0 reports, score 0, Low. Demo Clean Pty Ltd, AS64496.
- `203.0.113.45` — 47 reports, score 92, High. Categories: Hacking, Phishing, Brute-force.
- `203.0.113.78` — 38 reports, score 88, High.
- `198.51.100.87` — 33 reports, score 85, High.
- `198.51.100.23` — 29 reports, score 81, High.
- `192.0.2.14` — 24 reports, score 74, Medium.
- `192.0.2.200` and `198.51.100.200` — 0 reports, score 0, Low (clean demo IPs).

## Files

- `index.html` — the whole app, single file, works offline in a browser
- `README.md` — this file

## Testing

v100.0 re-test, 13 Dec 2026: `node --check` pass on the extracted script; jsdom **28/28 pass** (jsdom 31.0.1, from `~/workspace/test-v130/node_modules/jsdom`) — page loads with v100.0 title/footer and no third-party branding, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", stats 12 IPs / 4 High / 213 reports, all 12 known IPs TEST-NET only, check for `203.0.113.45` returns score 92 High with a 3-row breakdown, clean `203.0.113.12` returns 0 Low, real IPs `8.8.8.8` / `45.33.32.156`, real domain `example.com`, real ASN `AS15169` and non-TEST-NET subnet `10.0.0.0/24` are all refused with a TEST-NET explanation, `.test` domain and doc ASN `AS64497` lookups work, subnet `203.0.113.0/24` matches 4 with an average score, no-match `203.0.113.250` is logged, bulk check works and caps at 5, demo report saves in-browser only and a real-IP report is rejected, known filter/sort and row click work, Demo API tab works, theme toggle flips, persists and keeps its icon, check history records and clears, export/copy buttons do not throw, Clear log and Clear my reports work, and the 375px CSS check passes (600px media query, horizontal-scroll table wrappers, no fixed 400–999px widths).

v1.3 re-test, 13 Dec 2026: `node --check` pass; jsdom 12/12 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", check for `203.0.113.45` returns score 92 and is logged, no-match check is logged, demo report saves in-browser only and is logged, known-row click, Demo API tab and theme toggle work, Clear log works.

Suggested price if listed on Gumroad: US$19. Suggested GitHub repo (private, after approval): `Xgo-Abuse-IP-Checker`.

Not published to GitHub, Google Drive or Gumroad. Not merged with any other app.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
