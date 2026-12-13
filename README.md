# Xgo Abuse IP Checker — Demo — v1.3

An AbuseIPDB-style app, made better — original Xgo design, no AbuseIPDB branding, logos, or text copied.

## What's new in v1.3 — Peak Performance upgrade
- Faster lookups: a Map index (IP / domain / ASN, lowercased) is built once at load (was a linear scan with toLowerCase() per entry, per check); subnet checks still fall back to a scan only when a `/` is present.
- Faster tables: the known-IPs table is built in one innerHTML write with a single delegated click listener bound once (was 10 listeners re-bound on every report); the feed is built in one pass with no sort.
- User demo reports are now cached in memory and written to localStorage only on submit (was JSON.parse(localStorage) on every feed render).
- Demo log now builds entries with textContent instead of parsing innerHTML; `touch-action: manipulation` on buttons, below-fold cards use `content-visibility: auto`.
- No features removed, no prices changed. All features, demo labelling and honest limits unchanged.

## What's new in v1.2
- 2027-spec polish: glassy cards with soft shadows and rounded corners, tighter header, tabular numbers on scores/reports, larger touch targets (44px buttons, 48px check bar), focus-visible outlines, responsive phone + desktop layout, neat SVG icons (shield in header, sun in theme button — no emoji icons), and a small on-screen demo log ("Demo log · simulated entries only", timestamped, capped at 8, with Clear) for checks, demo reports and theme switches.
- Privacy note added on screen: demo reports stored in this browser only — nothing is sent anywhere, no account, no tracking.
- No price change. Demo data only — no live abuse database, no real reports sent.

## What's new in v1.1
- Summary count above the recent-reports feed: how many reports are shown, how many you added in this browser, how many are seeded demo entries, and the most common category.

**Demo data only — no live abuse database, no real reports sent.** Every IP, score, report and feed entry is invented example data in the file. Do not block, report or act on any entry in real life.

## What it does

- **Big check bar** — check an IP, domain, subnet (e.g. `203.0.113.0/24`) or ASN (e.g. `AS63949`)
- **Abuse confidence score 0–100** with a plain-English explanation (Low / Medium / High)
- **Report history** — number of demo reports, first/last seen, categories (hacking, spam, brute-force, phishing, malware)
- **Report an abusive IP** — a form that saves reports in the browser only (localStorage). Nothing is sent anywhere.
- **Recent reports feed** — seeded demo entries plus your local demo reports
- **Known IPs table** — 10 demo IPs, tap a row to check it
- **Demo API section** — example JSON request/response. No real API, no API key, no live lookups.
- **Dark / light mode** toggle

## Sample data

- `45.33.32.156` — 0 reports, score 0, Low. Fremont, United States, Linode LLC, AS63949.
- `203.0.113.45` — 47 reports, score 92, High. Categories: Hacking, Phishing, Brute-force.
- `185.220.101.5` — 38 reports, score 88, High.
- `8.8.8.8` and `1.1.1.1` — 0 reports, score 0, Low (well-known public DNS, in the demo only).

## Files

- `index.html` — the whole app, single file, works offline in a browser
- `README.md` — this file

## Testing

jsdom tests, 13 Dec 2026 — see the QA report delivered with the app. Run `node --check` on the extracted script to verify the JavaScript parses.

v1.2 re-test, 13 Dec 2026: `node --check` pass; jsdom 11/11 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", check for `203.0.113.45` returns score 92 and is logged, no-match check is logged, demo report saves in-browser only and is logged, theme toggle works with no emoji, Clear log works.

Suggested price if listed on Gumroad: US$19. Suggested GitHub repo (private, after approval): `Xgo-Abuse-IP-Checker`.

v1.3 re-test, 13 Dec 2026: `node --check` pass; jsdom 12/12 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", check for `203.0.113.45` returns score 92 and is logged, no-match check is logged, demo report saves in-browser only and is logged, known-row click, Demo API tab and theme toggle work, Clear log works.
