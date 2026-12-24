# commamusic.com

Comma's public website: one static page (`index.html`) that fills itself in from small data files. No WordPress, no database, no build step.

**Changelog:** the commit history of this repo. Write a clear commit message for every change; that is the record.

## Hosting

- **GitHub Pages**, from this repo (`commamusic/comma-website`), branch `main`, folder `/` (root). Every push to `main` republishes the site, usually within a minute or two.
- The `CNAME` file holds the custom domain (`commamusic.com`). Don't delete it, or the site falls back to `commamusic.github.io`.
- The repo is public, which GitHub's free plan requires for Pages. Never commit keys, passwords or private data here.
- Replaced the WordPress site on Bluehost. DNS switched and the domain verified on GitHub on 2026-12-23.
- Bluehost: the **domain** renews separately (auto-renew on; never let it lapse). The old **WordPress hosting** is prepaid to May 10, 2027 and is not renewing. The DNS records currently live in that hosting account's cPanel Zone Editor, so before May 2027, confirm with Bluehost that DNS survives the hosting ending (or move DNS to Cloudflare), and delete the legacy records that point at the old server (`162.241.24.110`).

## Domain and DNS (Bluehost)

The domain `commamusic.com` is registered at Bluehost, and its DNS records are managed there.

**Records that point the website at GitHub:**

| Type | Host | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `commamusic.github.io` |
| TXT | `_github-pages-challenge-commamusic` | the code from GitHub's org settings, under Pages (domain verification; keep it permanently) |

**Never change or delete these. Other systems depend on them:**

- **Email (Google Workspace):** the MX records, plus the Google TXT records (SPF, `google._domainkey` DKIM, DMARC, `google-site-verification`). Breaking these stops company email.
- **`catalog`:** still points `catalog.commamusic.com` at SourceAudio. The website stopped using it on 2026-12-24. Before SourceAudio is cancelled, forward it to `https://commamusic.com/catalog/` so links people already have keep working.

Before any DNS change, screenshot the full record list first.

## Editing the site

| What | Where |
|---|---|
| Albums shown on the page | `data/albums.json` (covers in `img/albums/`) |
| Placements | `data/placements.json` (images in `img/placements/`) |
| Brand logos | `data/brands.json` (images in `img/brands/`) |
| Partners | `data/partners.json` |
| Links: catalog, contact email, 411 brief, **music submissions form** | `data/settings.json` |
| Page text and layout | `index.html`, `css/site.css` |
| Behaviour (loading the data files, applying links) | `js/site.js` |

Links in `index.html` that carry a `data-link` attribute (`catalog`, `email`, `brief`, `submissions`) take their address from `data/settings.json`. Change them there, not in the HTML.

**Music submissions:** `submissionsUrl` points at the Tally form `https://tally.so/r/e5Ap00`, which feeds the composer application pipeline in Comma Music OS (`commamusic/comma-music-database`, System Truth, Domain 4A). If the form ever changes, update `settings.json` and the OS docs together.

## The catalog player

`catalog/index.html` is the Comma Player: every album, full tracks, reading live from Comma Music OS. It is one self-contained file; the master copy is `player/comma-player.html` in `commamusic/comma-music-database`. `player-test/` only forwards to it. In `data/albums.json`, `id` is the album code from the OS (for example `COMMA26269`), which is also the end of the album's address: `/catalog/#/album/COMMA26269`.

## Old WordPress addresses

The folders `audio-logos/`, `contact/`, `contact-us/`, `how-can-we-help/`, `music-sfx-library/`, `music-supervision/`, `original-music/`, `press/`, `submissions/`, `sync-supervision/` and `work-with-comma/` each hold a small page that redirects the old WordPress URL to the matching section of the homepage, so old links and search results keep working. Keep them.

## Files to watch

- `video/reel.mp4` (about 19 MB) is the largest file. GitHub rejects files over 100 MB, and big videos slow the page, so compress new videos before adding them.
