# Cloudflare Pages launch checklist

The repository is a plain static HTML site. Cloudflare Pages can deploy it directly from GitHub.

1. Sign in to Cloudflare and open **Workers & Pages**.
2. Choose **Create application** and continue to **Pages**.
3. Select **Import an existing Git repository**.
4. Authorise the Cloudflare Workers & Pages GitHub App to access this repository: `maannfiverr-ops/the-rupee-brief`.
5. Select the `main` branch.
6. Choose **None** as the framework preset.
7. Set the project name to `the-rupee-brief` if Cloudflare says that name is available. The resulting hostname is based on the project name; use whatever exact URL Cloudflare assigns.
8. Use these build settings:
   - Production branch: `main`
   - Build command: `exit 0` (or leave it blank; the site has no build step)
   - Build output directory: `.` (the repository root, where the top-level `index.html` lives)
9. Select **Save and Deploy**.
10. Open the deployment and confirm the homepage, every article and the calculator load correctly.
11. If the assigned hostname is not `the-rupee-brief.pages.dev`, update every canonical URL, Open Graph URL, JSON-LD URL and entry in `sitemap.xml` to the actual deployed URL. Commit the update and let Cloudflare redeploy.
12. Add the deployed URL to Google Search Console and submit `/sitemap.xml`.

Do not add Google Analytics, advertising tags or affiliate links until the privacy and disclosure pages accurately describe the services being used.

Official instructions: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/ and https://developers.cloudflare.com/pages/get-started/git-integration/
