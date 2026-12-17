# Getting the feeds onto a real public URL — GitHub Pages

No payment tier, no server to run, no install on your laptop. GitHub Pages
just serves static files (HTML/JSON) from a repo, for free, forever, on
a public personal GitHub account.

## 1. Create a GitHub account (skip if you already have one)

github.com → Sign up. Free, no credit card.

## 2. Create a new repository

- Click the **+** in the top right → **New repository**.
- Name it something generic — this becomes part of your public URL, so no
  customer name. e.g. `ev-charging-localization-demo`.
- Keep it **Public** (required for free Pages hosting on a personal account).
- Click **Create repository**.

## 3. Upload the files

- On the new repo's page, click **Add file → Upload files**.
- Drag in everything from this `github_pages/` folder, **including the
  `per_station_feeds/` subfolder** — GitHub's uploader preserves folder
  structure, so `per_station_feeds/feed-DE-Dealer-03.json` stays at that
  same path on the published site. This subfolder is not optional: it's
  what the Dynamic Data Feed URL actually resolves to (see below).
- Scroll down, click **Commit changes**.

## 4. Turn on GitHub Pages

- Go to the repo's **Settings** tab → **Pages** (left sidebar).
- Under "Build and deployment" → **Source**, choose **Deploy from a branch**.
- Branch: `main`, folder: `/ (root)`. Click **Save**.
- Wait about a minute, then refresh — GitHub shows you the live URL, something like:
  ```
  https://yourusername.github.io/ev-charging-localization-demo/
  ```

## 5. Set this up in Qompose — Dynamic Data Feed, resolved per charging station

This demo uses the real Dynamic Data Feed mechanism
(support.navori.com/en/articles/871974-dynamic-data-feeds): positional
placeholders `[1]`, `[2]` in one feed URL, resolved per-player from that
player's own Variables #1 and #2 by index — not by name. One feed
registration and one Template serve every charging station; nothing
per-station to duplicate in Qompose.

- **Pricing feed** — register in Data Feed Manager with URL:
  ```
  https://yourusername.github.io/ev-charging-localization-demo/per_station_feeds/feed-[1]-[2].json
  ```
- **Charger availability feed** (second, independent feed, same mechanism) — register with URL:
  ```
  https://yourusername.github.io/ev-charging-localization-demo/per_station_feeds/availability-[1]-[2].json
  ```
- **Per player** — Player Properties → Variable → add **two** Variables,
  in this order (the placeholders are positional, so entry order is what
  decides `[1]` vs `[2]`):
  1. Key `market_tag`, value `DE` / `FR` / `NL`
  2. Key `station_code`, value matching that player's own station exactly
     as named in your Qompose tree: `Dealer-03`, `Station-04`, `Station-01`,
     or `Station-02`.

  A player with Variable #1 = `NL` and Variable #2 = `Station-01` then
  automatically resolves and loads `feed-NL-Station-01.json` and
  `availability-NL-Station-01.json` — nothing else to configure per
  station. Station-01 and Station-02 are both in the Netherlands and will
  share language/currency formatting, but each resolves its own distinct
  price and live availability, since the station — not just the country —
  is part of the resolved path.
- Bind the Template's zones to the feed's columns once; that binding then
  works for every station, since the URL — not the Template — is what
  changes per player.

Test each resolved URL in a browser tab first (e.g. swap `[1]-[2]` for
`DE-Dealer-03`) — it should show plain JSON text, not a 404 or GitHub's
own page. Once that works, paste the `[1]-[2]`-form URL into Qompose's
Data Feed Manager.

## Also useful (not required for Qompose)

- `feed.json` and `availability-feed.json` at the repo root are
  human-readable copies with all four stations side by side — handy for
  a quick look, but Qompose never fetches these directly.
- `html5-app.html` is a reference copy of the Approach 2 demo (client-side
  resolution via the Player SDK, reading the same two Player Variables by
  name and rendering a visible "DE · DEALER-03" style station-id line) —
  you've already uploaded this directly into Qompose, so this copy is
  just a backup, not something you need to point anything at.
- `index.html` (served at the site's root `/`) documents both approaches
  and links to everything above.

## One thing to know about GitHub Pages

It's genuinely static — no server-side code runs, and it never looks at
a query string. That's exactly why the Dynamic Data Feed pattern here
uses the placeholders as part of the *file name*
(`feed-[1]-[2].json`) rather than `?market_tag=...&station_code=...`
query parameters: a static host would ignore a query string and always
return the same file regardless, but it serves a different real file for
a different path without any server logic at all. If you ever edit a feed
file later, repeat step 3 (upload the new version, commit) and it goes
live again in about a minute.

## Before you make the repo public

Run a quick check over every file in this package for any real customer
name before uploading — this package only ever uses the generic "EV
Stations" placeholder brand, never the actual prospect's name, precisely
so it's safe to host on a public repo and demo live without exposing who
the pitch is for.
