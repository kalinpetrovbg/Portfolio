# Kalin Petrov — Portfolio

A responsive, single-page portfolio of public projects and learning collections. The new static site lives in `site/` and uses HTML, CSS and original inline SVG concept illustrations (not product screenshots). No framework, JavaScript, build step or runtime dependencies are required. The previous Streamlit implementation remains in the repository.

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

Edit the project cards in `site/index.html`. The current portfolio includes public personal repositories, excluding the portfolio itself as a card, plus the public Umera product website. Private repositories are intentionally not exposed. The footer links to this portfolio source. Research-stage projects are labeled accordingly.
