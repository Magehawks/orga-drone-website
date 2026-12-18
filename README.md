# Orga Drone website

Static landing page for [Orga Drone](https://github.com/Magehawks/orga-drone).

## Local preview

Open `index.html` in a browser. No build step, dependencies or backend.

## Publishing

1. Merge the landing-page PR into `main`.
2. Under **Settings → Pages → Build and deployment**, select **GitHub Actions**.
3. Deploy at https://magehawks.github.io/orga-drone-website/.

## Product information

- Source: [Orga Drone (MIT license at v2.4.0)](https://github.com/Magehawks/orga-drone/blob/v2.4.0/LICENSE)
- Optional ready-to-run Windows edition: [itch.io](https://magehawks.itch.io/orga-drone), €12 minimum, one-time purchase. Keep displayed pricing in sync with itch.io.
- Product demo: [YouTube](https://www.youtube.com/watch?v=VTQaWbFyTe0). The user-initiated player does not request YouTube until clicked.

## Search and analytics

- Submit the URL-prefix property `https://magehawks.github.io/orga-drone-website/` in Google Search Console and submit `sitemap.xml`. Ownership verification and indexing are external steps; neither is enabled by this repository.
- The site includes a canonical URL, social preview metadata, and SoftwareApplication structured data. Update these if the public URL or price changes.
- Visitor analytics are disabled by default; no third-party analytics request is made. For lightweight analytics, create a free hosted GoatCounter account at https://www.goatcounter.com/ (reasonable usage; donation-supported), verify that you own the instance, and edit the empty `goatcounter-endpoint` meta tag in index.html to the exact HTTPS endpoint shown in your dashboard. Review data collection settings and provide appropriate privacy information before enabling. Do not put secret/API keys in the repository. The public counting endpoint is not a secret.
- After deployment, open the live page and verify pageviews and the `itch-windows`, `demo-play`, and `youtube-direct` click events in GoatCounter. Clicks are not purchases; compare with itch.io's dashboard separately. Ad blockers may suppress tracking.
- Please keep the GitHub Pages site focused on the open-source project and documentation; actual transactions remain on itch.io. Review [GitHub Pages usage limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) before expanding commercial features.

The website is maintained separately from the desktop application.
