# commercetools storefront — Claude Code scaffold

This repo is a starting point for building a **commercetools storefront** with Claude Code. The
official commercetools plugin is **pre-configured** in `.claude/settings.json` — Claude Code installs
it from the [commercetools marketplace](https://github.com/commercetools/commercetools-ai-plugins) at
session start (locally and on the web) and keeps it auto-updated. So the `commercetools-storefront`
skill, the platform/checkout skills, and the project-setup/deploy commands are available with no manual
install.

## Build a storefront

Ask Claude to **follow the `commercetools-storefront` skill** and scaffold a Next.js storefront, then
deploy it. A good first message:

> Build a commercetools storefront in this repo, then deploy it. Follow the commercetools-storefront
> skill. My project key is `<KEY>`, region `<REGION>`. Build against the project's existing sample
> data.

## Connect your project (credentials)

The storefront talks to your commercetools project via a **Frontend B2C/B2B API client**. When Claude
asks, create one in Merchant Center (Settings → Developer settings → API clients → the *Frontend B2C*
or *Frontend B2B* template), copy it as **environment variables**, and paste the `export CTP_*` block
into the chat — Claude writes it to `.env`. **Never commit `.env`.** Build against the project's
existing **sample data** (this flow does not import your own catalog).

## Deploy

Use the plugin's deploy command (deploy to Vercel or Netlify). Deployment credentials are handled in
the session — keep secrets out of the repo and commit history.

## Keeping current

The skills/commands come from the plugin and **auto-update** from upstream — don't hand-edit them here.
To improve the commercetools guidance, contribute to
[`commercetools/commercetools-ai-plugins`](https://github.com/commercetools/commercetools-ai-plugins).
