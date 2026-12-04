# Resengi Website

Marketing and financials site for Resengi, served at
[www.resengi.io](https://www.resengi.io). Static HTML/CSS/JS plus a Flutter web project that renders the live charts.

## Structure

```
.
├── index.html, why.html, services.html,
│   financials.html, opensource.html, contact.html  # Static pages
├── css/style.css                                   # All styles
├── js/main.js                                      # Nav, mobile menu, CSV table
├── data/expenses.csv                               # Source of truth for financials
├── images/, icons/, favicon.svg, og-image.png      # Assets
├── charts/                                         # Flutter project: live charts
│   └── README.md                                   #   (financials.html iframe)
├── llms.txt, llms-full.txt                         # LLM-friendly site summaries
├── sitemap.xml, robots.txt, .well-known/           # SEO / hosting config
└── .github/workflows/                              # CI/CD
```

The static pages are hand-written HTML. The Flutter project
under `charts/` is the only part that needs compiling; the deployed site serves its build output at `/flutter-charts/`, which `financials.html` loads in an iframe.

The demos on `opensource.html` are the packages' own example apps. Each
package's repository deploys its example to GitHub Pages, which serves it at
`/<package>/` on this domain, and the page loads it from there in an iframe.

## Local development

For pure HTML/CSS/JS edits, just open the file in a browser. No server needed unless you want to test the financials page (which fetches the CSV via `fetch()` and needs a real origin).

The demos on `opensource.html` load only on the deployed domain, where GitHub Pages serves them; anywhere else their cards show the failed state.

## Deployment

GitHub Pages, deployed by GitHub Actions (`.github/workflows/deploy.yml`).
On every push to `main` the workflow copies the static files, builds the
Flutter project into the copy, and deploys it. Pull requests run the same
build without deploying.

The custom domain (`www.resengi.io`) is set in the repository's Settings →
Pages.

## Editing common things

**Adding an expense row.** Append to `data/expenses.csv`. The financials table and the charts both read from this file at runtime.

**Editing copy on a static page.** Edit the relevant `*.html` directly. If the change is also reflected in the LLM summaries, update `llms.txt` and `llms-full.txt` to match.

**Changing chart appearance or behavior.** See `charts/README.md`.

**Updating an open-source package.** Each package's repository deploys its demo when it publishes, and `opensource.html` shows the version pub.dev lists, so neither needs a change here. The package descriptions are copied from pub.dev: when one changes, update its card and JSON-LD entry in `opensource.html`, and `llms.txt` and `llms-full.txt`, to match.

**Adding a new page.** Create the HTML file, add it to the nav in every existing page (header and footer), and add an entry to `sitemap.xml`.

## Notes

- All icons are Lucide; see `icons/ATTRIBUTION.md`.
- The site assumes JavaScript for the financials table, the mobile nav, and the open-source demos and their versions. Static content (copy, hero, services, contact info) works without JS.
- Security contact and disclosure policy live in
  `.well-known/security.txt`.