# deknijf.com

Source of <https://deknijf.com>: a Hugo site on the PaperMod theme, with its own design on top. A push to `master` builds the site and deploys it to production on GitHub Pages (`.github/workflows/hugo.yml`). A pull request only builds.

`CLAUDE.md` and `WARP.md` are symlinks to this file.

## Commands

```bash
git submodule update --init --recursive   # the theme
hugo server -D --baseURL http://localhost:1313/ --appendPort=false
hugo --minify                             # production build, output in public/
```

The local `--baseURL` is required: `canonifyURLs` is on, so without it every asset link points to production and the page has no styles.

The Hugo version of the build is `HUGO_VERSION` in the workflow. Use the extended edition; the theme needs 0.158 or later.

## Layout

| Path | Content |
| --- | --- |
| `config.yml` | All site settings |
| `content/posts/` | Posts, Markdown with TOML front matter |
| `layouts/` | Templates that replace those of the theme |
| `layouts/shortcodes/` | Asides, callouts, pull quotes, diagrams |
| `layouts/partials/cover_img.html` | Cover image in several widths |
| `assets/css/extended/` | The design; the theme bundles these files in name order |
| `static/fonts/` | The web fonts, declared in `_fonts.css` |
| `static/images/sculptures/`, `static/images/og/` | Covers and their social-card versions |
| `themes/papermod/` | The theme, a git submodule; never edit it here |

## Rules

- Dark mode is the class `dark` on `body` for the styles of this site, and `data-theme` on `html` for those of the theme. The toggle sets both.
- `_prose.css` holds the base typography of post bodies, because the theme applies its own only to `.md-content`.
- The feed lists posts only: `config.yml` sets `hiddenInRss` for the pages at the top level.
- There are no tag or category pages. `tags` in the front matter of a post only fills the `article:tag` metadata.
- Only `*.jpg` is in Git LFS. Every other binary is tracked plain and marked `binary` in `.gitattributes`.
- After a theme or Hugo update, compare every page before and after, at mobile and desktop width and in both themes. The theme renames classes between versions.
