---
metatitle: Deploy a PortalJS Portal – PortalJS Arc or Self-Hosted
metadescription: Publish your PortalJS portal with /portaljs-deploy to PortalJS Arc (managed hosting on Cloudflare, a live <slug>.arc.portaljs.com URL), or self-host the static export on Vercel, Netlify, Cloudflare, S3, or nginx.
title: Deploy
description: Publish to PortalJS Arc with /portaljs-deploy, or self-host the static export anywhere.
---

**Goal:** take the portal live. The fast path is [`/portaljs-deploy`](/docs/skills/portaljs-deploy) to
[**PortalJS Arc**](/docs/arc) — Datopian-managed hosting. Or self-host the static export on
any host you like.

## The AI path — `/portaljs-deploy` → PortalJS Arc

```
/portaljs-deploy
```

[`/portaljs-deploy`](/docs/skills/portaljs-deploy) builds a static export, uploads it to
[PortalJS Arc](/docs/arc), and prints a live `https://<slug>.arc.portaljs.com` URL. It
**never reports success on a failing build**, and re-running redeploys the same slug in
place.

No separate login step — the first `/portaljs-deploy` on a new machine signs you in on demand (one
browser click via GitHub), saves the token to `~/.portaljs/credentials`, and reuses it on
later deploys. For CI, set `PORTALJS_TOKEN` instead. See the
[`/portaljs-deploy` skill](/docs/skills/portaljs-deploy) for details.

> [!info] Static only (for now)
> Arc serves static exports. The catalog template, `/portaljs-add-dataset`, `/portaljs-migrate`, and
> `/portaljs-connect-ckan` (SSG) all export cleanly. A portal that relies on `getServerSideProps`
> (SSR) isn't hosted on Arc yet — self-host it (below).

## The self-host path

Arc is optional — a portal is a standard static Next.js export you can host anywhere. Set
`output: 'export'` and `images: { unoptimized: true }` in `next.config.js`, then build:

```bash
npm run build     # writes the static site to out/
npx serve out     # preview locally
```

Upload `out/` to any static host:

```bash
npx cf@latest deploy ./out               # Cloudflare Workers (static assets)
npx vercel --prod                        # Vercel
npx wrangler pages deploy out            # Cloudflare Pages
netlify deploy --dir=out --prod          # Netlify
npx gh-pages -d out                      # GitHub Pages
```

### Cloudflare Workers

**Static export (`output: 'export'`):** install the [`cf` CLI](https://developers.cloudflare.com/cf/)
(`npm install --global cf@latest`), sign in with `cf auth login`, build with `npm run build`, and deploy `out/`
directly as an assets-only Worker with `cf deploy ./out`. No config file is required — `cf` names
the Worker after `name` in `package.json`. You can also connect your Git repository via
[Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) or deploy in
CI with a locked dev dependency (`npm install --save-dev cf@latest`) and `npx cf deploy ./out` using `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`
([Use `cf` in CI](https://developers.cloudflare.com/cf/ci/)).

To customize the Worker name, custom domains, or 404 behavior (for example, serving Next.js's
generated `out/404.html`), install `cf` as a dev dependency (`npm install --save-dev cf@latest`) and add an
optional [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/)
(if converting your project to ESM, use `next.config.mjs` with `export default`):

```ts
import { defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "my-portal",
    compatibilityDate: "2026-03-01",
    assets: {
      notFoundHandling: "404-page",
    },
  },
});
```

Keep deploying the built export with `cf deploy ./out` (`cloudflare.config.ts` configures runtime
[static asset behavior](https://developers.cloudflare.com/workers/static-assets/), not an output
directory path).

**SSR / dynamic routes:** for an SSR or CKAN portal that needs a server runtime on Cloudflare
Workers, use [vinext](https://vinext.dev/)
([Next.js on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)):

```bash
npx vinext check                  # check Next.js compatibility
npx vinext init                   # select Cloudflare Workers
npm run dev:vinext                # local development
npm run build:vinext              # production build
npx @vinext/cloudflare deploy     # deploy to Workers
```

(You can also deploy an SSR/CKAN portal to Vercel with `npx vercel` instead of a static export,
and set env vars like `DMS` in the Vercel dashboard.)

## Notes

- **Dynamic routes under static export** need `getStaticPaths` returning
  `{ fallback: false }`. The [catalog template](/docs/templates) pre-renders every manifest
  entry, so `/portaljs-add-dataset` and `/portaljs-migrate` portals export cleanly.
- **Environment variables:** for static export, inline client-side values at build time with
  `NEXT_PUBLIC_*`; for a Vercel/SSR deploy, set them in the Vercel dashboard.
- **Sub-path hosting (e.g. GitHub Pages):** if deploying to `https://user.github.io/repo/`,
  build the catalog template with `BASE_PATH=/repo` (and `SITE_URL=https://user.github.io/repo`
  for the DCAT feeds). Its `next.config.js` sets `basePath` from it, and the head links, data
  URLs and feed index follow. Other portals: set `basePath` in `next.config.js` directly.

## Where to go next

- **[PortalJS Arc](/docs/arc)** — how the managed hosting works.
- **[Theming](/docs/guides/theming)** — brand the portal before you ship it.

<DocsPagination prev="/docs/guides/connect-a-ckan-backend" next="/docs/guides/theming" />
