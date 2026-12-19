# HUICI deployment checklist

## GitHub

- Create or select a repository for the static site.
- Upload the contents of this folder to the repository root.
- Keep API tokens and credentials out of the repository.
- Set the default branch used by Cloudflare Pages.

## Cloudflare Pages

- Create a Pages project from the GitHub repository.
- Framework preset: None.
- Build command: none.
- Build output directory: `/` (repository root).
- Confirm the first Pages preview URL before attaching the custom domain.

## Domain and DNS

- Add `huicifaucet.com` as a custom domain in Cloudflare Pages.
- If DNS is managed by Cloudflare, follow the Pages-generated DNS record instructions.
- If the registrar is elsewhere, update nameservers or add the exact record Cloudflare provides.
- Verify both the apex domain and `www` behavior before launch.
- Do not replace existing mail records; preserve MX records for `huicichuwei@163.com`.

## SEO

- Confirm the canonical domain is `https://huicifaucet.com/`.
- Submit `/sitemap.xml` in the chosen search console after the site is live.
- Verify `/robots.txt` and `/llms.txt` are reachable.
- Review product images grabbed from the Alibaba.com store before publishing.

## Handover

- Save the GitHub repository URL, Cloudflare Pages project name and domain registrar details.
- To display your verified Gold Supplier video in about.html, copy your video's direct .mp4 URL from your Alibaba.com Video Center or Gold Certification page, and paste it into the src="" attribute of the <video> tag in about.html.
- Keep ownership email and recovery methods under the company account.
- Review product specifications, certifications, warranty wording and lead times before launch.
- Confirm all translated copy with a native-speaking reviewer if used for paid traffic.

## Change log

- Initial static B2B site created for Nan'an Huici Kitchen And Sanitary Ware Co., Ltd.
- Added premium gold / black / white visual system.
- Added English, Russian, Portuguese and Spanish language switcher.
- Added products, about, contact, FAQ and privacy pages.
- Added SEO metadata, Organization JSON-LD, FAQ JSON-LD, sitemap, robots and llms files.
- Grabbed and successfully integrated high-res product photos directly from the active Alibaba.com (国际站) store's hot products and top-performing categories (including black basin mixer, modern pull-down kitchen faucet, multi-function rainfall shower set, anti-odor floor drains, 304 braided flexible hoses, and single-cold washbasin taps).
- Added an elegant Gold Supplier Certification Video section in about.html with interactive playback control and placeholder (marked as to-be-filled/待补 in documentation).

Prepared with 郑在出海 | Warren | 微信：HK-1912
