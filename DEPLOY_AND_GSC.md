# ClipFit landing page: deploy + Google Search Console

Date: 2026-11-30 · Target URL: https://thuyngocha98.github.io/clipfit-links/ (GitHub Pages project site, repo `clipfit-links`)

## What's in this folder

| File | Status |
|---|---|
| `index.html` | NEW: SEO landing page (replaces the 3-link stub). One H1, FAQ (7 Q&A, 37–53 words each), JSON-LD Organization + SoftwareApplication + FAQPage, canonical/OG/Twitter = the real github.io URL, relative internal links |
| `img/` | NEW: 6 screenshots (webp, 540×960), `og-image.png` 1200×630, icons |
| `sitemap.xml` | NEW: home, privacy, terms |
| `privacy.html`, `terms.html`, `style.css` | UNCHANGED copies of the live files (byte-identical to the live site on 2026-11-30) |

No external scripts, fonts or trackers. Light/dark follows the system. Checked: 390 px and 1280 px, no horizontal scroll.
The Play link carries `utm_source=website&utm_medium=landing&utm_campaign=launch_102` (shows in Play Console acquisition).

## 1. Deploy (owner)

1. Copy everything in this folder (except this .md) into the root of the `clipfit-links` repo, overwriting `index.html`.
2. Commit and push. Wait 1–2 minutes for Pages to rebuild.
3. Check it is live (must print the github.io URL twice and HTTP 200 for the sitemap):
   ```bash
   curl -s https://thuyngocha98.github.io/clipfit-links/ | grep -io 'rel="canonical"[^>]*\|og:url"[^>]*'
   curl -s -o /dev/null -w "%{http_code}\n" https://thuyngocha98.github.io/clipfit-links/sitemap.xml
   ```
4. Optionally copy the new `index.html` + `img/` + `sitemap.xml` back into the app repo's `docs/` too, so both copies match.

## 2. Google Search Console (owner, needs your Google account)

1. https://search.google.com/search-console → **Add property** → **URL prefix** →
   `https://thuyngocha98.github.io/clipfit-links/` (with the trailing slash and the `/clipfit-links/` subpath).
2. Pick **HTML tag** and copy the `<meta name="google-site-verification" content="…">` tag.
3. In `index.html`, lines 9–10 are a commented placeholder. Replace the two comment lines with the real tag (or send me the
   token and I'll put it in), then push.
4. **Wait until it's live** before clicking Verify, otherwise Search Console says "meta tag not found":
   ```bash
   curl -s https://thuyngocha98.github.io/clipfit-links/ | grep google-site-verification
   ```
   Then click **Verify**. If it still fails, wait another minute and retry. Don't change the file.
5. **Sitemaps** → submit `sitemap.xml`. "Couldn't fetch" right after submitting is almost always the same timing issue:
   confirm HTTP 200 with the curl above and wait; it clears on its own.
6. **URL Inspection** → paste the homepage URL → **Request indexing**. Indexing can take a few hours to a few days.
7. A `robots.txt` isn't needed. A project site lives at a subpath, and crawlers only read robots.txt at the domain root.

## 3. After indexing

- Play Console → Store presence → Store settings → **Website**: set it to the landing URL (consistent signals for
  Google + AI answers).
- Optional check: https://search.google.com/test/rich-results with the URL. SoftwareApplication and FAQPage should parse.
  FAQ rich snippets are shown only for some sites, but the FAQ still helps AI answers cite the page.
- In ~1–2 weeks: Search Console → Performance shows which queries the page appears for. Send them to me and I'll tune
  the copy and the Play listing.
- Next steps in the plan: directories (AlternativeTo) pointing at this URL, then creator/listicle outreach.

## Claims on the page (all from MARKETING_HANDOFF_1.0.2.md "Safe to say")

Under 20 MB (Discord) and under 24 MB (Email); 111 MB → 17.9 MB in about 4 s on the Galaxy S10; Custom % free, exact MB
Pro with 3 tries; processed on the phone, no upload; no ads, no watermark. No price is written ("shown in Google Play").
Discord's 20 MB free limit is stated "as of late 2026". Re-check it if Discord changes the limit.
