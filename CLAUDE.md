# commercetools storefront — Claude Code scaffold

A starting point for building a **commercetools storefront** with Claude Code. The official
commercetools plugin provides the `commercetools-storefront` skill (plus the platform/checkout skills
and the project-setup/deploy commands) from the
[commercetools marketplace](https://github.com/commercetools/commercetools-ai-plugins).

The recommended first message **installs the latest plugin**, so you always run the current version —
there is nothing to keep up to date in this repo. (Locally, `.claude/settings.json` also auto-installs
it when you open the repo.)

## Build a storefront

A good first message:

> Install the latest commercetools plugin: run `/plugin marketplace add
> commercetools/commercetools-ai-plugins`, then `/plugin install commercetools@commercetools`. Then
> follow the `commercetools-storefront` skill to scaffold a Next.js storefront in this repo and deploy
> it. My project key is `<KEY>`, region `<REGION>`. Build against the project's existing sample data.

## Connect your project (credentials)

The storefront talks to your commercetools project via a **Frontend B2C/B2B API client**. When Claude
asks, create one in Merchant Center (Settings → Developer settings → API clients → the *Frontend B2C*
or *Frontend B2B* template), copy it as **environment variables**, and paste the `export CTP_*` block
into the chat — Claude writes it to `.env`. **Never commit `.env`.** Build against the project's
existing **sample data** (this flow does not import your own catalog).

## Deploy

Use the plugin's deploy command (deploy to Vercel or Netlify). Deployment credentials are handled in
the session — keep secrets out of the repo and commit history.

To improve the commercetools guidance, contribute to
[`commercetools/commercetools-ai-plugins`](https://github.com/commercetools/commercetools-ai-plugins) —
don't hand-edit skills here.
