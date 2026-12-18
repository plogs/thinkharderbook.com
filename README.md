# thinkharderbook.com

Website for *Think Harder: You Might Still Be Wrong* by Steve Isaacson.
Built with [Hugo](https://gohugo.io/) and the
[Bear Cub](https://github.com/clente/hugo-bearcub) theme.

## Write a post

```sh
hugo new content blog/my-post-title.md   # creates a draft
# edit content/blog/my-post-title.md in your editor
hugo server -D                            # preview drafts at http://localhost:1313/
```

The homepage, blog archive, RSS feed and sitemap update automatically.
Posts dated in the future are not shown until that date.

## Publish

This branch (`hugo-source`) is the source. The live site is the `master`
branch, checked out next to this folder in `../thinkharderbook.com`, and served
by GitHub Pages.

1. In the post, change `draft: true` to `draft: false`.
2. Commit the source:

   ```sh
   git add -A
   git commit -m "New post: My Post Title"
   ```

3. Deploy:

   ```sh
   ./deploy.sh --dry-run   # optional: build and list what would change
   ./deploy.sh             # build, bundle, copy into ../thinkharderbook.com, commit
   ./deploy.sh --yes       # same, then push without asking (goes live right away)
   ```

   Without `--yes` it asks before pushing. Answer `y` to push both branches and make
   the site live.

Each deploy keeps a bundle of the built site in `dist/` (not committed).
Never edit files in `../thinkharderbook.com` by hand; the next deploy replaces them.

## Where things live

| Path | What it is |
| --- | --- |
| `hugo.toml` | Site settings, including the Amazon and Goodreads links (`paperbackUrl`, `ebookUrl`, `goodreadsUrl`) and the homepage video (`introVideoId`) |
| `hugo.toml` → `[params.book]` | The book's editions: format, ISBN, pages, publication date. Add an edition here when it goes on sale; it feeds the search-engine data and the ISBN shown on the homepage |
| `content/blog/` | Blog posts, one Markdown file each |
| `content/excerpt.html` | The reading selections page (`/excerpt.html`) |
| `layouts/index.html` | Homepage (the book page) |
| `layouts/partials/` | Header, footer, recent-posts list, head tags |
| `layouts/partials/intro-video.html` | The featured video section on the homepage |
| `layouts/partials/book-jsonld.html` | Search-engine data (schema.org) for the book, built from `[params.book]` |
| `layouts/index.llms.txt` | `/llms.txt`, a plain-text guide to the book for AI tools. Editions come from `[params.book]`; the wording is in the template |
| `layouts/partials/seo_tags.html` | The theme's meta tags, minus Hugo's built-in microdata |
| `layouts/partials/review-invite.html` | The review invitation at the bottom of the homepage |
| `layouts/_default/baseof.html` | The theme's page skeleton, plus a version tag so browsers fetch new CSS after a deploy |
| `layouts/blog/` | Blog archive and post templates |
| `layouts/shortcodes/book-contents.html` | Book-style table of contents for posts (`{{< book-contents >}}`) |
| `assets/site.css` | All site styles (replaces the theme's stylesheet) |
| `static/` | Files copied as-is: images, fonts, sample PDF, CNAME, favicon |
| `static/assets/share.jpg` | The 1200×630 picture shown when a page is shared on social media (set by `images` in `hugo.toml`) |
| `deploy.sh` | Builds, bundles and deploys the site to `../thinkharderbook.com` |
| `themes/hugo-bearcub/` | The theme, as a git submodule. Don't edit it |

Everything custom is outside `themes/`, so the theme can be updated with:

```sh
git submodule update --remote themes/hugo-bearcub
```

## Fresh checkout

```sh
git clone --recurse-submodules git@github.com:plogs/thinkharderbook.com.git
# or, in an existing clone:
git submodule update --init
```

Requires Hugo extended 0.131 or newer (`sudo apt install hugo` on Debian 13).
