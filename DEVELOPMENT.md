# Development and releases

## Source baseline

Imported from `MyStillio_013_Beta_TEST(2).zip` on 2026-11-17.
This is version 0.1.3 Beta. Its match to the older Netlify live app has not been verified.
The original application files and IndexedDB identifiers are unchanged.

## Local development

Install Node.js 22 or later. No npm dependencies or installation step is required.

```sh
npm run dev
```

Open http://localhost:8080. Run `npm run build` to check JavaScript syntax and produce `dist/`.
Only the five public app assets are published; repository documentation and configuration are excluded.
The development server listens on the local computer only.

## Shared workflow

Create a feature branch, push changes, and open a pull request. CI must pass.
Test the Cloudflare Pages preview for the branch and have the other maintainer review before merging into `main`.
Enforce this with GitHub branch rules if the account plan supports it; rules are not configured by these files.
Use separate accounts with 2FA; never commit credentials, real backups, or user records.

## Hosting (Cloudflare Pages)

The repository is connected to the Cloudflare Pages project `ok-application` through Cloudflare's GitHub app.
Its settings (build command, output folder, production branch) live in the Cloudflare dashboard, not in this repository.
They should be `npm run build`, output `dist`, production branch `main`.

- Production: every push to `main` is built and published to https://ok-application.pages.dev.
- Previews: other branches get preview deployments, by default at `https://<branch>.ok-application.pages.dev`.
- Each commit shows a "Cloudflare Pages" check on GitHub with a link to its deployment.

The older live app is on Netlify, uploaded with Netlify Drop. `netlify.toml` is kept until that site is retired.
The Netlify address and the Cloudflare address are different browser origins: their data is separate.

Before a production change, export a JSON backup from the current live app.
Test add/save/reload, backup export/import, offline reload, and data retention across an update.
Roll back a bad release by rolling back to an earlier deployment in the Cloudflare Pages dashboard, or with a Git revert.
Code rollback does not roll back user data.

## Data and future Convex migration

Currently all records live in browser IndexedDB (`mystillio-db`, `records`, `state`).
No backend, accounts, cloud backup, or synchronization exists. Data belongs to the browser origin:
localhost, previews, and the live URL have separate stores. Export/import JSON explicitly to transfer data.
Do not use real user backups on public previews. Keep the production origin stable.

Convex is deferred. Before implementing it, define authentication, record ownership, server-side
authorization, separate development/production deployments, and a validated migration from exported JSON.
Keep current browser data until the cloud import and a recovery path are verified.
