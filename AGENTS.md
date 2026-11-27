# Instructions for AI assistants (Claude Code, Codex, Cursor, …)

GigaLink is a link-in-bio website: one plain HTML file (`site/index.html`, no build step) hosted on Cloudflare Pages. The person you're helping is probably **not a developer**: use plain language, give numbered steps for anything they must click, and do everything you can yourself.

## If they asked you to set it up
Follow `.claude/skills/setup-gigalink/SKILL.md` step by step. (Claude Code also offers it as the `setup-gigalink` skill.)

## If they ask for a change
1. Content (name, links, sections, colour) lives in the `SITE`, `SOCIALS` and `SECTIONS` lists inside `site/index.html`. Change those first; touch the drawing code below them only for new features.
2. Keep the `<title>` and description tags at the top of the file in step with `SITE.name` / `SITE.tagline`.
3. Preview before publishing: `npx --yes http-server@14.1.1 site -p 4321 -c-1`, then open http://localhost:4321/?debug. The debug panel must say "no problems found". Check phone width (375px) and desktop if you can see the page; most visitors come from Instagram/TikTok on a phone.
4. Show them the preview and **publish only after they say OK**:
   `npx --yes wrangler@4.40.0 pages deploy site --project-name PROJECT --branch main --commit-dirty=true`
   `PROJECT` is written in `MY-SITE.md`. Then open the live address and check the change is there.
5. If the folder is a git repo, commit after each published change so they can always go back.

## New pages (guides, a shop, a booking page…)
Make a folder per page, e.g. `site/guide/index.html` (address `/guide/`), copying the colours and fonts from `site/index.html`, with a "← Back" link to `/`. Link to it from a section item with `link: "/guide/"`.

## Hard rules
- **Keep wrangler pinned to 4.40.0.** Newer versions turn Pages projects into Workers projects, which need more permissions and give a different address. Never add a `wrangler.toml` or `wrangler.jsonc`.
- Everything in `site/` is public. Never put passwords, keys, private notes or personal phone numbers/addresses there. Their email address goes only in `SITE.email`, and only if they want an "Email me" button: anything in `site/` can be read by anyone, including spam bots.
- Keep photos small: resize to at most 800px wide and under ~300 KB before adding them.
- Don't add trackers, ads or outside scripts without asking. For visitor stats, suggest Cloudflare Web Analytics (free, no cookie banner): Cloudflare dashboard → Analytics & Logs → Web Analytics → add the site.

## Diagnosing problems (do this before asking the person anything)
- Open the page with `?debug` at the end, or read the browser console: the page lists anything wrong (missing links, unknown icons, photo not found).
- Deploy says "project not found": check the name in `MY-SITE.md`, or list projects with `npx --yes wrangler@4.40.0 pages project list`.
- Deploy says "not logged in" / "authentication error": run `npx --yes wrangler@4.40.0 login` again.
- Live site shows the old version: wait a minute, then reload with the cache skipped (Ctrl+Shift+R / Cmd+Shift+R).
