# Set up GigaLink

The illustrated version of this guide is at https://galvinbay.pages.dev/builds/gigalink/.

Takes about 20 minutes. You never need to write code.

## 0. What you need
- A computer (Windows or Mac).
- [Claude Code](https://claude.com/claude-code) (needs a Claude subscription).
  - Using ChatGPT? OpenAI's [Codex](https://openai.com/codex/) should work too (not tested yet). Not the normal ChatGPT chat: the setup needs an AI that can run commands on your computer.
- Your links and a photo of yourself.

## 1. Free Cloudflare account (3 minutes)
1. Go to https://dash.cloudflare.com/sign-up and make a free account. No card and no domain needed.
2. Verify your email.

## 2. Let Claude Code build it (15 minutes)
1. Make an empty folder, for example `gigalink` in your Documents.
2. Open Claude Code (or Codex) in that folder and paste:
   ```
   Set up GigaLink from github.com/gosubay/gigalink
   ```
3. Claude asks for your name, links, photo and colour. Answer in one message; skip anything you're not sure about.
4. Claude shows you a preview on your computer. Say what to change until you like it.
5. Claude asks you to log in to Cloudflare: a browser page opens, click **Allow**.
   - Afterwards the browser may say "localhost refused to connect". That's normal: the login already worked.
6. Claude publishes it and gives you your address, like `https://your-name.pages.dev`.

## 3. Put it in your bio (2 minutes)
- Instagram: Edit profile → Links → Add external link → paste your address.
- TikTok: Edit profile → Website → paste your address (TikTok only shows this field for some accounts).
- YouTube, Threads, X: paste it in the link field of your profile.

## 4. Changing it later
Open Claude Code in the same folder and ask, e.g. "Add my new video at the top and make it stand out". Claude shows a preview and publishes when you say OK.

Ideas: a page for your free guide, an email sign-up form, visitor stats (Cloudflare Web Analytics, free), your own domain name, a QR code for your business card.
