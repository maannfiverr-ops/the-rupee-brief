# Cloudflare Pages launch checklist

1. Sign in to Cloudflare and open **Workers & Pages**.
2. Choose **Create application → Pages → Connect to Git**.
3. Authorise Cloudflare to access the GitHub repository `maannfiverr-ops/the-rupee-brief`.
4. Select the `main` branch.
5. Choose **None** as the framework preset. The site is plain static HTML.
6. Leave the build command empty if allowed; otherwise use `exit 0`.
7. Set the build output directory to `.` (the repository root) if accepted by the current Pages setup.
8. Deploy and use the exact project URL Cloudflare assigns. Do not assume the desired subdomain is available.
9. Replace `https://the-rupee-brief.pages.dev` in canonical tags, Open Graph URLs, JSON-LD and sitemap with the actual deployed URL if it differs.
10. Open each article, category, policy and tool page on mobile and desktop.
11. Add the actual domain property or URL prefix in Google Search Console and submit `/sitemap.xml`.

Do not add Google Analytics, advertising tags or affiliate links until the related privacy and disclosure pages accurately describe them.
