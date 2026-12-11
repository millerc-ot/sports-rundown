# Sports Rundown

A daily morning sports rundown, published as a plain Hugo site on GitHub Pages:

https://millerc-ot.github.io/sports-rundown/

Push a new post to `main`. GitHub Actions builds the site with Hugo 0.172.0 and deploys it with `actions/deploy-pages`. There is no theme submodule. Layout, CSS, and shortcodes live in this repo.

## How the site works

- Posts are Markdown files at `content/rundowns/YYYY-MM-DD.md`. One file per morning. The filename is the date.
- The home page lists those posts newest first. The latest one is featured at the top; the rest sit under "Earlier rundowns". `/rundowns/` is the full archive.
- Dates on the site are printed with Hugo (`time.Format` / `.Date.Format`). The visible date follows the `date` field in front matter. `timeZone` in `hugo.toml` is `America/New_York`.
- `baseURL` is `https://millerc-ot.github.io/sports-rundown/`. That `/sports-rundown/` path is what makes CSS and links resolve on a project site. Leave it in place.
- The layout is one column, system fonts, and light or dark from `prefers-color-scheme`. The only JavaScript is the X embed loader, and it is added only on pages that use the `x` shortcode.
- `public/` is build output. It is gitignored. Do not commit it.

## Add a morning post

Create `content/rundowns/YYYY-MM-DD.md`, or run `hugo new rundowns/YYYY-MM-DD.md`. The archetype copies the filename into `date`. Commit the file to `main` and push. `draft` must be `false`, or omitted. `draft: true` hides the file.

`buildFuture` is on, so a post dated today still publishes if Actions runs early in UTC.

### Front matter

```yaml
---
title: "Morning rundown"
date: 2026-12-11
draft: false
summary: "One-sentence headline for this morning."
---
```

| Field | What it is |
| --- | --- |
| `title` | The title of that morning's rundown. |
| `date` | `YYYY-MM-DD`, the same day as the filename. This sorts the home page and is the date Hugo prints. |
| `summary` | The headline. It shows under the title and on the home page. |
| `draft` | `false` to publish. |

### Sections

Use these headings, in this order. Skip a section with one line ("Nothing this morning.") instead of filling it with a guess. Put each shortcode directly under the score it belongs to.

```markdown
## Ohio State headline

Away U 00, Ohio State 00. Why it leads the morning.

{{< x url="https://x.com/handle/status/1234567890123456789" caption="Why this post is blowing up." >}}

## College Football / CFP

Away U 00, Home U 00. Where it sits in the playoff picture.

{{< youtube id="VIDEO_ID" caption="Why this clip is blowing up." >}}

## Recruiting

- **Player, School** — what changed.

## NBA

Away 00, Home 00. What mattered.

{{< youtube url="https://youtu.be/VIDEO_ID" caption="Why this clip is blowing up." >}}

## Steph Curry & Caitlin Clark

- **Steph Curry:** what happened, if anything.
- **Caitlin Clark:** what happened, if anything.

## Jeff Gilbert articles

- **Outlet:** [Headline](https://example.com/article) — why it is in the rundown.

## Outside the Usual

One item that is not part of the usual beats.
```

`content/rundowns/2026-12-11.md` is a sample placeholder (`draft: false`) so the format renders. Its scores and clips are examples, not results. Replace that file's body when the first real morning is ready, or add the next day's file beside it.

## Shortcodes

Both take an optional `caption`: one sentence on why the clip or post is blowing up. The caption is printed under the embed.

### X / Twitter

Pass the post URL (`x.com` or `twitter.com`).

```markdown
{{< x url="https://x.com/handle/status/1234567890123456789" caption="Why this post is blowing up." >}}
```

`platform.twitter.com/widgets.js` is included only on pages that contain this shortcode. Before it runs, a few lines of script set `data-theme` to `dark` or `light` from the device's `prefers-color-scheme`, so the embed follows the same mode as the page.

### YouTube

Pass an 11-character video ID or a YouTube URL (`watch`, `youtu.be`, `embed`, `shorts`, or `live`). The iframe uses the privacy-enhanced host `https://www.youtube-nocookie.com`. Shorts get a vertical frame.

```markdown
{{< youtube id="VIDEO_ID" caption="Why this clip is blowing up." >}}

{{< youtube url="https://www.youtube.com/watch?v=VIDEO_ID" caption="Why this clip is blowing up." >}}

{{< youtube url="https://youtu.be/VIDEO_ID" >}}
```

A URL or ID the shortcode cannot parse fails the build, so a typo does not ship a broken embed.

## Local build

Install Hugo 0.172.0, then from the repo root:

```bash
hugo --minify
```

That writes `public/`. To preview:

```bash
hugo server
```

The home page is at http://localhost:1313/sports-rundown/ because of the project-site path in `baseURL`.

## GitHub Pages

The workflow is `.github/workflows/hugo.yml`. It runs on every push to `main`, installs Hugo 0.172.0 from the `hugo_extended_0.172.0_linux-amd64.tar.gz` release archive, runs `hugo --minify`, and deploys with `actions/deploy-pages`.

One repository setting has to be flipped or the deploy job cannot publish:

**Settings → Pages → Build and deployment → Source → GitHub Actions**

No save button. After that, the Actions tab shows "Build and deploy" for each push to `main`.
