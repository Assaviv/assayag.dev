# Aviv Assayag — Portfolio

Personal portfolio for Aviv Assayag, built with Astro. The site is a static page with responsive layouts and four selectable color themes.

## Features

- Profile hero with CV download and contact links.
- Work cards for ControllerDeck, BypassLogic, and SaveApp, and a GitHub contribution graph for `Assaviv`. The graph shows the latest 60 days in a 3-row by 20-column grid (4 by 15 on small screens) and follows the active site theme.
- Travel section with an interactive map of past trips.
- Writing, About, and a Contact form that delivers messages to `aviv@assayag.dev` through Resend on Cloudflare Pages.
- In-page search, opened with the Search button or `Ctrl K` / `⌘ K`.
- Theme switcher: Night, Daylight, Ember, and Ocean.

## Run locally

Requirements: Node.js and npm.

```sh
npm install
npm run dev
```

Astro prints the local development URL (usually `http://localhost:4321`). To create and preview the static production build:

```sh
npm run build
npm run preview
```

The generated site is written to `dist/`.

## GitHub contribution graph

The graph requests public contribution data from the GitHub Contributions API when the page loads. To include private contribution counts, set `GITHUB_TOKEN` for the build to a GitHub personal access token with the `read:user` scope. The Astro build queries GitHub's GraphQL API and embeds the resulting calendar in the static page; the token is not sent to site visitors or included in the output.

For local builds, copy `.env.example` to `.env` and set the token there. For Cloudflare Pages, add `GITHUB_TOKEN` as a secret environment variable for the build. Do not commit `.env` or paste the token into source files. If the token is missing, invalid, or lacks the required scope, the graph falls back to public contribution data.

## Contact form email

The Contact form posts to `/api/contact`, which the Cloudflare Worker routes to `functions/api/contact.ts` and sends through [Resend](https://resend.com/). To enable delivery, create a Resend API key and verify a sending domain, then configure `RESEND_API_KEY` and `RESEND_FROM_EMAIL` as Worker secrets. Set `RESEND_FROM_EMAIL` to a sender address on the verified domain (for example, `Portfolio <contact@your-verified-domain.com>`). The variable names are listed in `.env.example` for reference; values must be set in the Cloudflare Worker environment and are never bundled into the site. Astro's local development server does not run this Worker.

## Edit the portfolio

- Profile text, navigation, project cards, writing entries, and social links: `src/data/site.ts`.
- Travel map data: `src/data/travel.ts`; its photos: `public/travel/`.
- Page sections and reusable UI: `src/components/`.
- Contact form UI: `src/components/Contact.astro`; its email handler and Worker entry point: `functions/api/contact.ts` and `functions/worker.ts`.
- Page composition: `src/pages/index.astro`.
- Shared layout and document metadata: `src/layouts/Base.astro`.
- Global layout, typography, theme variables, and shared styles: `src/styles/global.css`.
- Search behavior, theme selection, and navigation highlighting: `src/scripts/site.js`.
- Images: `src/assets/` and `public/projects/`. A project card's `image` value is the name of a `.webp` file in `public/projects/`, without the extension.
- CV: `public/AvivCV.pdf`.

## Deploy

The project builds a static site and deploys it as Cloudflare Worker static assets, with the Worker handling `/api/*` routes:

- Build command: `npm run build`
- Build output directory: `dist`

The configured canonical site URL is `https://assayag.dev` in `astro.config.mjs`.

## Project instructions and change history

Repository-level agent guidance is in [`AGENTS.md`](AGENTS.md). Contributors and coding agents must keep this README accurate and add a concise entry to [`CHANGELOG.md`](CHANGELOG.md) whenever they change application behavior, content, configuration, or developer setup.
