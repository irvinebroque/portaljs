---
metatitle: Deploy Your PortalJS App
metadescription: Learn how to deploy your PortalJS app seamlessly. Follow our step-by-step guide for deployment best practices.
title: PortalJS - Deploying your PortalJS app
description: 'Learn how to deploy PortalJS apps to Vercel and Cloudflare'
---

Finally, let's learn how to deploy PortalJS apps to Vercel or Cloudflare (Workers or Pages).

> [!tip]
> Although we are using Vercel and Cloudflare in this tutorial, you can deploy apps in any hosting solution you want as a static website by running `npm run build` with `output: 'export'` and distributing the contents of the `out/` folder.

## Push to a GitHub repo

The PortalJS app we built up to this point is stored locally. To allow Vercel or Cloudflare to deploy it from Git, we have to push it to GitHub (or another SCM supported by these hosting solutions).

- Create a new repository under your GitHub account
- Add the new remote origin to your PortalJS app
- Push the app to the repository

If you are not sure about how to do it, follow this guide: https://nextjs.org/learn/basics/deploying-nextjs-app/github

> [!tip]
> You can also deploy using our Vercel deploy button. In this case, a new repository will be created under your GitHub account automatically.
> [Click here](#one-click-deploy) to scroll to the deploy button.

## Deploy to Vercel

The easiest way to deploy a PortalJS app is to use Vercel, a serverless platform for static and hybrid applications developed by the creators of Next.js.

To deploy your PortalJS app:

- Create a Vercel account by going to https://vercel.com/signup and choosing "Continue with GitHub"
- Import the repository you created for the PortalJS app at https://vercel.com/new
- During the setup process you can use the default settings - no need to change anything.

When you deploy, your PortalJS app will start building. It should finish in under a minute.

When it’s done, you’ll get deployment URLs. Click on one of the URLs and you should see your PortalJS app live.

> [!tip]
> You can find a more in-depth explanation about this process at https://nextjs.org/learn/basics/deploying-nextjs-app/deploy

## One-Click Deploy

You can instantly deploy our example app to your Vercel account by clicking the button below:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdatopian%2Fportaljs%2Ftree%2F59d816c73aa3569733ce26cf6c471d24b155d760%2Fexamples%2Flearn&project-name=my-data-portal&repository-name=my-data-portal&demo-title=PortalJS%20Learn%20Example&demo-description=PortalJS%20Learn%20Example%20-%20https%3A%2F%2Fportaljs.org%2Fdocs&demo-url=learn-example.portaljs.org&demo-image=https%3A%2F%2Fportaljs.org%2Fassets%2Fexamples%2Fbasic-example.png)

This will create a new repository on your GitHub account and deploy it to Vercel. If you are following the tutorial, you can replicate the changes done on your local app to this new repository.

## Deploy to Cloudflare Workers

### Static export

Build your static export (`out/`) with `output: 'export'` and `images: { unoptimized: true }` in `next.config.js`, then deploy directly with the [`cf` CLI](https://developers.cloudflare.com/cf/) — no config file required:

```bash
npm install --global cf@latest
cf auth login             # sign in locally
npm run build             # writes the static site to out/
cf deploy ./out           # deploys ./out as an assets-only Worker
```

You can also connect your GitHub repository directly in the Cloudflare dashboard using [Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/), or deploy from CI with a locked dev dependency (`npm install --save-dev cf@latest`) and `npx cf deploy ./out` using `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` ([Use `cf` in CI](https://developers.cloudflare.com/cf/ci/)).

To customize the Worker name, custom domains, or 404 handling (such as serving Next.js's generated `out/404.html`), install `cf` as a dev dependency (`npm install --save-dev cf@latest`) and add an optional [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) (if converting your project to ESM, use `next.config.mjs` with `export default`):

```ts
import { defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "my-data-portal",
    compatibilityDate: "2026-03-01",
    assets: {
      notFoundHandling: "404-page",
    },
  },
});
```

### Server-side rendering (SSR)

If your PortalJS app uses server-side rendering (`getServerSideProps`, API routes, or dynamic App Router routes), deploy it on Cloudflare Workers with [vinext](https://vinext.dev/) (see [Next.js on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)):

```bash
npx vinext check                  # check Next.js compatibility
npx vinext init                   # select Cloudflare Workers
npm run dev:vinext                # local development
npm run build:vinext              # production build
npx @vinext/cloudflare deploy     # deploy to Workers
```

## Deploy to Cloudflare Pages

To deploy your PortalJS app to Cloudflare Pages, follow this guide:

https://developers.cloudflare.com/pages/framework-guides/nextjs/deploy-a-static-nextjs-site/

Note that you don't have to change anything - just follow the steps, choosing the repository you created.

<DocsPagination prev="/opensource/docs/showing-metadata" next="/opensource/howtos/analytics" />
