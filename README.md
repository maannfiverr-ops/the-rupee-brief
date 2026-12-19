# The Rupee Brief

An independent English-language financial education publication for readers in India.

## Structure

- `index.html`: homepage
- `articles/`: five starter explainers
- `categories/`: topic hubs
- `tools/`: emergency-fund planner
- `assets/`: shared CSS, JavaScript and favicon
- Publication pages: about, editorial policy, corrections, privacy, disclaimer, affiliate disclosure and contact
- `robots.txt` and `sitemap.xml`: crawler guidance

## Deploy with Cloudflare Pages

This is a plain static HTML site. In Cloudflare Pages, connect this GitHub repository:
- Repository: `maannfiverr-ops/the-rupee-brief`
- Production branch: `main`
- Framework preset: None
- Build command: leave blank (or use `exit 0` if the interface requires a command)
- Build output directory: `/` is not required; use `.` as the project root if accepted by the dashboard. If Cloudflare requires a dedicated output directory, set it to the repository root.

After deployment, use the actual `*.pages.dev` URL assigned by Cloudflare. Update canonical URLs in HTML and `sitemap.xml` if the assigned project subdomain differs from `the-rupee-brief.pages.dev`.

## Before launch and monetisation

1. Check every page and source link on the deployed site.
2. Verify the sitemap in Google Search Console.
3. Add analytics only after updating the Privacy Policy to describe the service.
4. Add advertising only after receiving approval and updating the Privacy Policy.
5. Clearly identify affiliate links and sponsorships.
6. Review finance and tax claims against current primary sources before publishing.

Search rankings and AdSense approval cannot be guaranteed. The starter articles are editorial drafts and should receive human fact-checking before being treated as final publication copy.
