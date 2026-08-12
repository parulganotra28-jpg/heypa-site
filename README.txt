heypa.net — production deploy bundle
Generated 2026-08-12
Canonical host: https://heypa.net  (apex, no www)

DEPLOY WITH ONE COMMAND
From INSIDE this folder:

    vercel link      (first time only)
    vercel --prod

"vercel link" asks:
  Set up ...?                  -> y
  Which scope?                 -> your account
  Link to existing project?    -> y
  Existing project name?       -> deploy

After linking once, every future update is just:  vercel --prod

CHECK YOU ARE IN THE RIGHT FOLDER FIRST
Run "ls". You must see index.html, services, niches, blogs, sitemap.xml
listed directly. If you instead see a single folder named "deploy",
run "cd deploy" first. Deploying from the wrong level is why an earlier
attempt appeared to succeed but changed nothing.

VERIFY AFTER DEPLOY
  heypa.net/robots.txt                    loads
  heypa.net/sitemap.xml                   loads, 21 urls, no www
  heypa.net/favicon.ico                   loads
  heypa.net/services/peptide-seo-canada   does NOT 404
  View source on that page: real copy present before any JS runs

Then in Search Console submit https://heypa.net/sitemap.xml

WHAT IS HERE
  21 HTML files, one per URL, each with its own title, meta description,
  canonical and pre-rendered body copy. Google indexes them without
  running JavaScript.

  index.html                     /
  services/index.html            + 7 service pages
    organic-seo, ai-seo, local-seo, link-building,
    ecommerce-seo-dubai, peptide-seo-dubai, peptide-seo-canada
  niches/index.html              + cannabis-seo, peptide-seo, law-seo
  blogs/index.html               + 5 posts
  case-studies/index.html
  contact/index.html
  sitemap.xml, robots.txt, vercel.json
  favicon.ico (real ICO: 16/32/48), favicon-16/32/48/96/144/192/512.png,
  favicon.svg, apple-touch-icon.png, site.webmanifest
  support.js, assets/

TWO THINGS THAT MUST NOT CHANGE
1. Do NOT add a catch-all rewrite to /index.html in vercel.json.
   That made every URL serve identical HTML and blocked indexing.
2. Do NOT deploy the single-file "Send to Vercel" bundle to this domain.
   If the live site ever shows "Unpacking...", that is what happened:
   it is one page with no sitemap and no robots.txt. Redeploy this folder.

DOMAIN
Apex heypa.net is canonical. Keep www.heypa.net as a redirect to it
in Vercel > project > Settings > Domains. If you ever switch to www,
the canonicals, sitemap and robots all have to be regenerated to match.
