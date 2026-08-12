heypa.net — flat site bundle for GitHub upload
Generated 2026-08-12
Canonical host: https://heypa.net (apex, no www)

WHY EVERYTHING IS IN ONE FLAT FOLDER
GitHub's web uploader does not reliably accept folders, so this build has
no folders at all — 49 files, all at the top level. Select them all and
drag them in one go.

URLs are still clean and nested. vercel.json rewrites them:
  /services/organic-seo   ->  services-organic-seo.html
  /niches/cannabis-seo    ->  niches-cannabis-seo.html
  /blogs/peptide-seo-in-uae -> blogs-peptide-seo-in-uae.html
Visitors and Google only ever see the clean URL.

UPLOAD
1. github.com/parulganotra28-jpg/heypa-site
2. Add file > Upload files
3. Select ALL 49 files inside this folder and drag them in
4. Commit. Existing files are overwritten automatically.

DELETE THE OLD STRAY FILES
The earlier upload left files that are no longer used. Delete these from
the repo if present: any folder named deploy, services, niches or blogs.
The loose favicons and images are still correct — leave those.

THEN CONNECT VERCEL
Vercel > deploy project > Settings > Git > Connect Git Repository >
heypa-site. Framework Preset: Other. Build Command: empty.
Output Directory: empty.

From then on: change files in GitHub -> heypa.net updates itself.

VERIFY AFTER DEPLOY
  heypa.net/robots.txt                    loads
  heypa.net/sitemap.xml                   loads, 21 urls
  heypa.net/favicon.ico                   loads
  heypa.net/services/peptide-seo-canada   loads, does NOT 404
  View source there: real copy before any JS runs

Then submit https://heypa.net/sitemap.xml in Search Console.

CONTENTS
  21 page files    index.html + 20 flat page files
  vercel.json      the URL rewrite map — without this, subpages 404
  sitemap.xml, robots.txt
  support.js       app runtime — without this nothing renders
  13 images        brand logos and blog images (blog images compressed
                   from ~3 MB total down to ~250 KB)
  favicons         favicon.ico (real ICO), 7 PNG sizes, SVG,
                   apple-touch-icon, site.webmanifest
