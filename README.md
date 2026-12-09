# latexpad-site

Live at <https://srxyt.github.io/latexpad-site/>.

Static landing page for [latexpad](../latexpad). One file, no build step, no
tracking. Open `index.html` directly or serve the folder:

```sh
python3 -m http.server 8000
# http://localhost:8000
```

## What is here

```
index.html            the whole page: markup, CSS and ~15 lines of JS
assets/hero.*         dark Dracula shot, used in the hero and the third feature
assets/detail.*       crop of the editor and page, used in the first feature
assets/grammar.*      light palette with the spelling/grammar panel open
assets/themes.*       theme gallery over One Dark
```

Screenshots are real captures of the app running the showcase paper, exported
as WebP with a PNG fallback. Replace them with fresh captures when the UI
changes; keep the 1560×940 size so the layout does not shift.

## Before publishing

1. **The links assume the repository is public.** The page points at
   `github.com/SRXYT/latexpad` and its `/releases/latest`. If the repo stays
   private, either publish a releases-only mirror or change the three links in
   `index.html` to wherever the binaries live.
2. **The licence line says MIT.** `Cargo.toml` already declares MIT. If the
   project is published under a different licence, change it in the hero note,
   the support band and the footer.
3. **Donation links.** The support band offers `ko-fi.com/srxyt` (one-off) and
   `github.com/sponsors/SRXYT` (recurring). The Sponsors page returns 200 only
   once the profile is published in the Sponsors dashboard; until then GitHub
   redirects it to the profile.
4. **Claims stay measured.** The numbers come from the README's stress probe
   and from the screenshot's own status bar. If a number changes, change it in
   both the ledger and the hero caption.

## Deploy

Everything is static and all asset paths are relative, so the folder works at a
domain root or under a subpath (`/latexpad-site/`).

**GitHub Pages** — free for public repositories (a private repo needs GitHub Pro
for Pages; the site contains no app code, so a public `latexpad-site` repo is
usually the simplest):

```sh
cd latexpad-site
git init -b main
git add .
git commit -m "latexpad landing page"
gh repo create SRXYT/latexpad-site --public --source=. --push
```

Then *Settings → Pages → Deploy from a branch → main / (root)*, or:

```sh
gh api --method POST /repos/SRXYT/latexpad-site/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

The site appears at `https://srxy.github.io/latexpad-site/`.

**Cloudflare Pages** — free, fast, custom domain and TLS included. Dashboard:
*Workers & Pages → Create → Pages → Upload assets* and drop this folder (build
command empty, output `/`). Or from the terminal:

```sh
npx wrangler pages project create latexpad-site
npx wrangler pages deploy . --project-name latexpad-site
```

**Netlify** — drag the folder onto <https://app.netlify.com/drop> for an instant
URL, then connect a Git repo for updates.

**Your own server** — any static file server works:

```sh
caddy file-server --root . --listen :8080
# or: python3 -m http.server 8080   (local preview only)
```

Custom domain: buy one (~$10–15/year), then either add it in the host's dashboard
(Cloudflare/Netlify handle DNS and TLS) or, on GitHub Pages, set it under
*Settings → Pages → Custom domain* and point `www` at `srxy.github.io` plus the
four apex `A` records GitHub documents.

Before the URL is public: publish the app repo (or change the GitHub/release
links), replace the sponsor and Ko-fi handles, and consider self-hosting the
Google Fonts request if the page's privacy claim should hold for the page too.

The only network dependency is Google Fonts (Newsreader, IBM Plex Sans, IBM
Plex Mono). To make the page fully self-hosted, download the three families as
woff2 and replace the `<link>` with local `@font-face` rules.
