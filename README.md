# Kalin Petrov — Portfolio

A responsive professional portfolio with 14 personal projects, experience, skills and certifications. The new static site lives in `site/` and uses HTML, CSS and original inline SVG concept illustrations (not product screenshots). No framework, JavaScript, build step or runtime dependencies are required. The previous Streamlit implementation remains in the repository.

## Local preview

```sh
python -m http.server 8000 --directory site
```

Open http://localhost:8000.

## Cloudflare deployment

For Cloudflare Pages, connect the GitHub repository `kalinpetrovbg/Portfolio` and select:

| Setting | Value |
|---|---|
| Production branch | main |
| Framework preset | None |
| Build command | Leave blank |
| Build output directory | site |
| Root directory | Repository root |

Alternatively, Cloudflare recommends Workers Static Assets for new static projects. The root `wrangler.jsonc` declares the asset directory; connect the repository using Workers Builds and use `npx wrangler deploy` as the deploy command. A Cloudflare account and deployment authorization are required.

After deployment, the Cloudflare dashboard provides a public URL. A purchased domain is optional. Add a custom domain to the deployed project through Cloudflare when ready. Do not assume a domain is available before checking registration.

- [Pages static HTML](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/)
- [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
- [Pages custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/)

## Updating projects

Edit the project cards in `site/index.html`. The current portfolio includes public personal projects, selected private engineering projects and the Umera AI-first ERP platform, linked through its public product website. SoftUni coursework is represented by the two original certificates, not project cards. Private projects are described without exposing source code or linking to inaccessible repositories. The footer links to this portfolio source. Research-stage projects are labeled accordingly.

The Weather Route card uses the original Android store icon (`site/images/projects/weather-route-app-icon.png`). The previous cloud-and-sun logo is preserved unchanged at `site/images/projects/weather-route-logo.svg` for future use.

## Deployment roadmap

The main portfolio is deployed through Cloudflare Pages (project `portfolio`). Project availability labels distinguish existing websites from planned demonstrations. The target is zero incremental hosting cost wherever practical, using provider free tiers within their limits. No unprovisioned subdomain is linked as live.

| Project | Proposed next step |
|---|---|
| [DiagonalDB](https://kalinpetrovbg.github.io/DiagonalDB/) | Version 1.0.0 with a local agent server, a [browser demo](https://kalinpetrovbg.github.io/DiagonalDB/#playground) and published AgentBench results |
| RandomDB | Research concept site; no engine or security guarantee claimed |
| Umera ERP | AI-first ERP ecosystem encompassing ERP, intelligent ERP modules and ERP Store; in active development; public product website |
| LearniKal | Live AI-powered adaptive learning platform |
| MovieML | Machine learning recommendation platform; 1.0.0 release candidate; live demo at [movieml.kalin-petrov.com](https://movieml.kalin-petrov.com/); production acceptance pending |
| Job Hunt Scraper | Review source terms and create a safe demo |
| Football Manager | Live web game at [pythonmanager.duckdns.org](https://pythonmanager.duckdns.org/); Android version available for testing |
| [DirtyBytes](https://kalinpetrovbg.github.io/DirtyBytes/) | AI-powered image and video content scanner for web and Windows; runs locally using Falconsai and NudeNet. [GitHub](https://github.com/kalinpetrovbg/DirtyBytes) |
| VisitTurkey | Review Django security and persistent database before deployment |
| [KalinBet](https://github.com/kalinpetrovbg/Kalin-Bet) | Public event-driven iGaming engineering prototype; no public demo |
| [DrawAsPro](https://kalinpetrovbg.github.io/Draw-As-Pro/) | Web and Android diagram editor with nested diagrams, sketch recognition and visual history. [Android APK](https://github.com/kalinpetrovbg/Draw-As-Pro/releases) · [Source code](https://github.com/kalinpetrovbg/Draw-As-Pro) |
| [Weather Route](https://kalinpetrovbg.github.io/Weather-Route/) | Weather-aware road trip planner for web and Android, with arrival-time forecasts, alternative routes and city forecasts; [Android APK](https://github.com/kalinpetrovbg/Weather-Route/releases); review public provider terms before scaling |
| [AskMyPDF](https://kalinpetrovbg.github.io/Ask-My-PDF/) | Live browser edition; optional local AI models require compatible hardware. [GitHub](https://github.com/kalinpetrovbg/Ask-My-PDF) |

Hosting accounts, credentials, DNS and live endpoints must be verified before changing any availability labels. Free-tier limits and pricing may change. CV, LinkedIn and AWS verification links are intentionally not invented.

Machine-readable resources: `site/portfolio.json`, `site/llms.txt`, `site/sitemap.xml`, and `site/robots.txt`.

### Project link policy

Featured order: LearniKal, DiagonalDB, Umera, Football Manager. When a project has a confirmed public deployment, both its artwork and title must link to that deployment, as must its primary `url` in `portfolio.json` and its entry in `llms.txt`. Keep GitHub as a separate source link when available; use the repository as the primary link until a public deployment is confirmed, if it is public. Private projects without a public deployment use non-linked artwork and title. Keep the visual and machine-readable project order synchronized.

### Professional profile sources

The owner-provided LinkedIn profile export is the source for six roles, four education records, three listed certifications, top skills and language proficiency. EGT Digital responsibility summaries are retained from the existing owner-supplied portfolio. The site does not publish the source PDF or its contact email. The credentials not listed in this export are omitted from the current public list; issue and expiry dates not supplied by the export are not asserted. Profile data is manually synchronized in HTML, `portfolio.json` and `llms.txt`; the project does not automatically scrape LinkedIn.
