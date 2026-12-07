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

When it's ready, change `draft: true` to `draft: false` in the post, then commit
and push. The homepage, blog archive, RSS feed and sitemap update automatically.
Posts dated in the future are not shown until that date.

## Where things live

| Path | What it is |
| --- | --- |
| `hugo.toml` | Site settings, including the Amazon link (`amazonUrl`) |
| `content/blog/` | Blog posts, one Markdown file each |
| `content/excerpt.html` | The reading selections page (`/excerpt.html`) |
| `layouts/index.html` | Homepage (the book page) |
| `layouts/partials/` | Header, footer, recent-posts list, head tags |
| `layouts/blog/` | Blog archive and post templates |
| `assets/site.css` | All site styles (replaces the theme's stylesheet) |
| `static/` | Files copied as-is: images, fonts, sample PDF, CNAME, favicon |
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
