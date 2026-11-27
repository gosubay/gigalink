---
name: setup-gigalink
description: Set up GigaLink, a free link-in-bio website (a Linktree replacement) on Cloudflare Pages. Use when the person says "set up GigaLink", "set up my bio site", pastes github.com/gosubay/gigalink, or wants to replace Linktree with their own site.
---

# Set up GigaLink

The person is probably not a developer. Plain language, one step at a time, do everything you can yourself. Tell them roughly how long each wait takes.

## 1. Get the files
- If `site/index.html` is not in the current folder, download the kit into it: `git clone https://github.com/gosubay/gigalink .` (the folder must be empty). No git? Download https://github.com/gosubay/gigalink/archive/refs/heads/main.zip, unzip it, and move the contents of `gigalink-main` into the current folder.
- Check that Node.js works: `node --version`. If it's missing, help them install the LTS version from https://nodejs.org (on Windows `winget install OpenJS.NodeJS.LTS` works), then open a new terminal.

## 2. Ask for their content (one message, all optional)
Ask for these in a single, friendly message. Anything they skip keeps the sample text, which they can change later:
1. Name as it should appear on the page, and one line about what they do.
2. Links to their social accounts (Instagram, TikTok, YouTube, …).
3. Their 1–5 most important links, in order (newest video, free guide, shop, booking page…). Which one should stand out?
4. A photo of themselves: drag the file into this chat, or put it in the `site` folder. Square works best.
5. A favourite colour, or "keep the green".
6. An email for an "Email me" button, or none.

## 3. Fill in the page
- Edit only the `SITE`, `SOCIALS` and `SECTIONS` lists in `site/index.html`, plus the `<title>`/description tags at the top.
- Their important links go in the "links" section; mark the one that should stand out with `hot: true`.
- **Delete the sample sections and items they have nothing for.** Never leave `example.com` or `yourname` links on a published page.
- Photo: copy it into `site/` as `avatar.jpg` (resize to about 400×400 if it's big) and set `SITE.avatar: "avatar.jpg"`.

## 4. Preview
- Start a local preview: `npx --yes http-server@14.1.1 site -p 4321 -c-1` (keep it running) and open http://localhost:4321/?debug.
- The debug panel at the bottom must say "no problems found". Fix anything it lists.
- Ask them to look at it (on a phone-sized window too) and tell you what to change. Repeat until they're happy.

## 5. Log in to Cloudflare
- They need a free Cloudflare account (https://dash.cloudflare.com/sign-up, no card). Ask if they have one; wait if not.
- Run `npx --yes wrangler@4.40.0 login`. A browser page opens: they click **Allow**. Tell them that afterwards the browser may say "localhost refused to connect", and that's normal.

## 6. Publish
- Pick the address with them: `NAME.pages.dev`, where NAME is lowercase letters, numbers and dashes (e.g. their handle). Suggest one.
- Create the project: `npx --yes wrangler@4.40.0 pages project create NAME --production-branch main`. If Cloudflare says the name is taken or invalid, suggest another.
- Publish: `npx --yes wrangler@4.40.0 pages deploy site --project-name NAME --branch main --commit-dirty=true`.
- Read the real address from the output (Cloudflare sometimes adds letters to the name). A brand-new address can take a minute or two before it opens.
- Open the address yourself (or fetch it) and check it shows their name.

## 7. Save and finish
- Write `MY-SITE.md` in the folder with: the project name, the live address, the date, and the publish command. Future sessions read it.
- If git is available, commit everything ("My GigaLink site, first version").
- Tell them, in plain words:
  1. Their address, and how to put it in their bio: Instagram → Edit profile → Links → Add external link; TikTok → Edit profile → Website (TikTok shows the website field only for some accounts).
  2. How to change it later: open Claude Code in this same folder and just ask.
  3. Three things they could ask for next: a free-guide page, visitor stats (Cloudflare Web Analytics, free), their own domain name.
