# DatLab blog

Jekyll site (theme Minima 3, `auto` skin: light/dark follows the reader, via `remote_theme` pinned to a commit) published by GitHub Pages at **https://datlq95.github.io**.
No build step here: GitHub builds the site on every push to `main`.

## One-time setup

1. On github.com create a **public** repo named exactly **`DatLQ95.github.io`**, without a README.
2. Push this folder:
   ```bash
   git remote add origin https://github.com/DatLQ95/DatLQ95.github.io.git
   git push -u origin main
   ```
3. Repo → **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)`.
4. Wait ~1 min, open https://datlq95.github.io. Build status: the repo's **Actions** tab.

## Writing a post

- New file `_posts/YYYY-MM-DD-short-title.md`:
  ```markdown
  ---
  layout: post
  title: "My post title"
  date: 2026-12-10 20:00:00 +0100
  categories: homelab
  ---

  Text in Markdown.
  ```
- Dates are not shown: `_config.yml` sets `hide_date: true` for every post. The date stays in the file (ordering,
  feed, sitemap) but is not printed on the post or the home page list; set `hide_date: false` in a post to show it.
  Add `permalink: /short-title/` to keep the date out of the URL too.
- Images: put them in `assets/img/` and use `![alt text](/assets/img/name.png)`.
- Drafts: keep them in `_drafts/` (not published) or on a branch. A post with a future `date` is not published
  until that date (`future: false`), **and only on the first build after it**: GitHub builds only on a push or a
  manual rebuild (`gh api -X POST repos/DatLQ95/DatLQ95.github.io/pages/builds`).
- Series: posts with `series: home-network` and `part: N` in the front matter; the part list lives in
  `_data/home_network_series.yml` and is shown by `{% include home-network-series.html current=N %}`. Link only to
  posts that are already published: `{% post_url %}` to a future post fails the whole build.
- Publish: `git add`, `git commit`, `git push`. Live in ~1 min.

## Local preview (optional)

macOS ships Ruby 2.6, too old for the `github-pages` gem. Without a newer Ruby, just push and check the live site.
With Ruby >= 3.0 installed (e.g. via `rbenv`/`ruby-install`):

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --drafts   # http://127.0.0.1:4000
```

## Own domain (later)

Buy a domain, add a `CNAME` file containing it (e.g. `blog.example.com`), set the DNS record (`CNAME` →
`datlq95.github.io`, or the GitHub Pages `A` records for an apex domain), then enable *Enforce HTTPS* under
Settings → Pages. `datlab.duckdns.org` cannot be used: DuckDNS has no CNAME records and points at the home IP.

## Files

| Path | Purpose |
|------|---------|
| `_config.yml` | Site title, URL, theme (+ pinned ref), plugins, `minima:` skin, nav pages, footer social links, post defaults (`hide_date`) |
| `index.md` | Home page: list of posts (minima `home` layout) |
| `about.md` | About page |
| `home-network.md` | Top-bar page for the home network series (series list) |
| `_posts/` | Published posts |
| `_drafts/` | Unpublished drafts (not built by GitHub Pages) |
| `_layouts/post.html`, `_layouts/home.html` | Copies of Minima's at the pinned commit, plus `hide_date` support; re-copy when the pin moves |
| `_data/home_network_series.yml` | Parts of the home network series (part, title) |
| `_includes/home-network-series.html` | Series list: published parts linked |
| `Gemfile` | Local preview only; GitHub ignores it |
