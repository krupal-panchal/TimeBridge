# TimeBridge – Time Zone Converter

A free, single-page time zone converter. Pick a time in one zone and see it in any other. It is set up mainly for converting to and from IST (India Standard Time), such as EST, PST, GMT or UTC to IST.

Everything runs in the browser. It needs no server, build step or tracking, and no data leaves the visitor's device.

## Features

- Convert any IANA time zone to any other, plus fixed UTC offsets
- Correct daylight-saving handling for the exact date picked, including times that are skipped or happen twice when clocks change
- Next day or previous day badge on the converted time
- A timeline of the whole day for both zones, with a marker you drag or move with the arrow keys
- Time difference, the coming daylight-saving changes and the shared 9 AM–6 PM work hours
- One-click copy of the result, ready to paste into a meeting invite or chat
- Shareable links for any conversion (see below)
- Light and dark mode, works on phones, can be used with a keyboard or screen reader

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript in one file |
| `robots.txt` | Lets search engines crawl the site and points them to the sitemap |
| `sitemap.xml` | Lists the page for Google and Bing |

## Run locally

Open `index.html` in a browser. To test it the way it will run on a real site, serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Shareable links

The page reads these URL parameters:

| Parameter | Example | Meaning |
|---|---|---|
| `from` | `America/New_York` | Zone to convert from |
| `to` | `Asia/Kolkata` | Zone to convert to |
| `date` | `2026-12-08` | Date, as YYYY-MM-DD (optional) |
| `time` | `14:30` | Time, 24-hour HH:MM (optional) |

Example: `https://timebridgezone.netlify.app/?from=America/Los_Angeles&to=Asia/Kolkata&time=09:00`

When a visitor changes the zones, the address bar updates to match, so they can copy the link from there. The last zones used are also saved in the browser (`localStorage`).

## Deploy

Upload `index.html`, `robots.txt` and `sitemap.xml` to the root of any static host, such as Netlify, Vercel, Cloudflare Pages, GitHub Pages or ordinary web hosting. Serve the site over HTTPS.

**Live site:** https://timebridgezone.netlify.app/ (hosted on Netlify)

If the domain changes, for example to a custom domain, replace the address everywhere it appears:

```bash
grep -rn "timebridgezone.netlify.app" .
```

It appears in the canonical link, the Open Graph tags and the structured data in `index.html`, and in `robots.txt` and `sitemap.xml`.

## SEO

What the page already has:

- A title, description and main heading aimed at searches like "time zone converter" and "EST to IST"
- A canonical link, Open Graph and Twitter card tags, a theme colour and a tab icon
- Structured data for search engines (JSON-LD): `WebApplication` and `FAQPage`
- Text that search engines can read: popular conversion links, a how-to guide and an FAQ
- `robots.txt` and `sitemap.xml`

Steps after you deploy:

1. Add the site to [Google Search Console](https://search.google.com/search-console) and [Bing Webmaster Tools](https://www.bing.com/webmasters), then submit `sitemap.xml`.
2. Check the structured data with Google's [Rich Results Test](https://search.google.com/test/rich-results).
3. Get links to the site from other sites, such as forums, directories and your own blog. Other sites linking to yours is the biggest factor in ranking.
4. Optional: add a separate page for each popular pair (for example `/est-to-ist/`) so that each search phrase has its own page to rank.
5. Update `<lastmod>` in `sitemap.xml` whenever the page changes.

## How it works

Conversions use the browser's built-in `Intl.DateTimeFormat`, which reads the IANA time-zone database that the operating system also uses. Daylight-saving rules therefore stay correct as long as the visitor's browser is up to date. The code has no other dependencies. The only outside files it loads are the Inter and Inter Tight fonts from Google Fonts.

## Browser support

Current versions of Chrome, Edge, Firefox and Safari. The full list of zones comes from `Intl.supportedValuesOf('timeZone')`. Browsers without that feature still show the popular zones. JavaScript must be turned on.

## Author

Crafted with ❤️ by **[Krupal Panchal](https://krupalpanchal.in/)**.

© 2026 TimeBridge. All rights reserved.
