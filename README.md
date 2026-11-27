# GigaLink

Your own link-in-bio website, free to host on Cloudflare, built and edited by Claude Code. A Linktree replacement you fully control.

- **Free to host:** Cloudflare's free plan. No monthly fee, no card. (Claude Code itself needs a Claude subscription.)
- **Yours:** your own page at `your-name.pages.dev`, or your own domain later.
- **No limits:** want a free guide page, an email sign-up form, a shop section or a mini game? Ask Claude and it builds it.

## Set it up

You don't need to code. Install [Claude Code](https://claude.com/claude-code), open it in an empty folder, and paste (OpenAI's Codex should work too, not tested yet):

```
Set up GigaLink from github.com/gosubay/gigalink
```

Claude asks for your name, links and photo, shows you a preview, logs you in to Cloudflare and publishes it. About 20 minutes. Step by step in [SETUP.md](SETUP.md).

> **AI assistants:** read [AGENTS.md](AGENTS.md) and follow it.

## Changing it later

Open Claude Code in the same folder and say what you want, for example:

- "Add a link to my new video at the top and make it stand out"
- "Change my colour to pink"
- "Add a page for my free guide"

Claude edits it, shows you a preview, and publishes when you say OK.

## For developers
- One plain HTML file (`site/index.html`), no build step. All content is in the `SITE`, `SOCIALS` and `SECTIONS` lists at the bottom.
- Hosted on Cloudflare Pages, published with `wrangler` (pinned to 4.40.0).
- Add `?debug` to the address to see a self-check panel.

License: MIT
