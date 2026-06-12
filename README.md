# commercetools storefront — Claude Code scaffold (template)

A GitHub **template** for building a [commercetools](https://commercetools.com) storefront with
**Claude Code**. The commercetools plugin (the `commercetools-storefront` skill, the platform/checkout
skills, and the project-setup/deploy commands) is **pre-configured** in `.claude/settings.json`, so it
auto-installs the moment Claude opens this repo — locally or on the web. Nothing to install by hand.

## 1. Create your repo from this template

Click **[Use this template → Create a new repository](../../generate)** (top of the GitHub page).
Make it **private**, in your own account. Now you have your own copy — call it e.g.
`my-commercetools-storefront`.

## 2. Give Claude access to your repo (web)

Install the **[Claude GitHub app](https://github.com/apps/claude/installations/new)** and grant it
access to your new repo (pick it under *Only select repositories*, or *All repositories*). This is
**required** for the web flow — enabling the GitHub *connector* inside Claude is **not** enough on its
own; without the app installed on the repo, the magic link below will keep asking you to pick a repo.

## 3. Open it in Claude Code

### On the web — the magic link

Open your new repo directly in Claude Code on the web with this URL (swap in **your** `owner/repo`):

```
https://claude.ai/code?repositories=YOUR_GITHUB_USERNAME/my-commercetools-storefront
```

That's the no-prompt magic link: it preselects your repo and drops you into a fresh session with the
plugin already loaded. Then just type a first message (see step 3).

> **Prefill the prompt too (optional).** `claude.ai/code` accepts a `prompt` parameter alongside
> `repositories`, so you can open the repo *and* prefill the build instruction in one link:
> ```
> https://claude.ai/code?repositories=YOUR_GITHUB_USERNAME/my-commercetools-storefront&prompt=Build%20a%20commercetools%20storefront%20in%20this%20repo%2C%20then%20deploy%20it.%20Follow%20the%20commercetools-storefront%20skill.
> ```
> URL-encode the prompt text. You still press **Enter** to start. (For very long prompts, use
> `prompt_url=<url-to-a-text-file>` instead.) This is what the commercetools "Build with AI" bridge
> uses to launch per-use-case storefronts from this template.

### Locally

Clone your repo and open it in Claude Code (or Cursor) — the plugin installs from
`.claude/settings.json` on the first session. (The GitHub app step above is web-only.)

## 4. Ask Claude to build

A good first message:

> Build a commercetools storefront in this repo, then deploy it. Follow the commercetools-storefront
> skill. My project key is `<KEY>`, region `<REGION>`. Build against the project's existing sample data.

Claude will scaffold a Next.js storefront and, when ready, deploy it with the plugin's deploy command.

## 5. Connect your project (credentials)

The storefront talks to your commercetools project via a **Frontend B2C/B2B API client**. When Claude
asks, create one in Merchant Center (Settings → Developer settings → API clients → the *Frontend B2C*
or *Frontend B2B* template), copy it as **environment variables**, and paste the `export CTP_*` block
into the chat — Claude writes it to `.env`. **Never commit `.env`.**

See [`CLAUDE.md`](./CLAUDE.md) for the full details (deploy, sample-data note, keeping the plugin
current).
