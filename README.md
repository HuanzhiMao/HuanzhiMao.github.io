# huanzhimao.com

Personal academic site. Built with [Jekyll](https://jekyllrb.com) and
[Minimal Mistakes 4.28.1](https://github.com/mmistakes/minimal-mistakes/releases/tag/4.28.1).
The theme's layouts, includes, Sass, JavaScript, and UI translations are vendored
in this repository; keep them in sync with the version pinned in `Gemfile`.

## Running it

```sh
bundle install
bundle exec jekyll serve                              # preview at localhost:4000
JEKYLL_ENV=production bundle exec jekyll build        # production build
```

This needs Homebrew's Ruby (3.3), not macOS system Ruby 2.6, which has no Jekyll.
On a new machine, two things commonly go wrong:

- `Could not find 'bundler' (…) required by your Gemfile.lock` means the shell
  picked up `/usr/bin/bundle`. Homebrew is set up in `~/.zprofile`, which zsh
  only reads for login shells, so a non-login terminal (VS Code's integrated
  terminal, for one) misses it. Fix the current shell with
  `eval "$(/opt/homebrew/bin/brew shellenv)"`, or put that line in `~/.zshrc`
  to fix every shell.
- `Invalid US-ASCII character` in the Sass step means no UTF-8 locale is set.
  Export `LANG=en_US.UTF-8`, or prefix the command with it.

Both are already handled in `~/.zshrc` on the primary dev machine, so the two
commands above should just work there.

`Gemfile.lock` is gitignored, so regenerating it with `bundle install` is safe.

## Editing content

The site is a single page. Everything on it is data-driven, so routine updates
mean editing YAML, not HTML:

| What | Where |
| --- | --- |
| News items (newest first) | `_data/news.yml` |
| Publications (newest first) | `_data/publications.yml` |
| Projects | `_data/projects.yml` |
| About / Beyond research prose | `index.html` |
| Name, bio line, social links | `_config.yml` (`author:`) |
| Section anchors in the header nav | `_data/navigation.yml` |

Each publication's author string is rendered with the site author's name
emphasized automatically; the name to match is `author_highlight` in `_config.yml`.

## Theme customizations to preserve when upgrading

- `_layouts/home.html` — renders the single-page profile; no post listing and no
  archive page title.
- `_includes/footer.html` — no social links or feed; copyright uses the author's name.
- `_includes/home/` — the news, publications, and projects section templates.
- `_sass/custom/_variables.scss` — overrides the theme's `!default` variables.
- `_sass/custom/_site.scss` — styles for the homepage sections.
- `assets/css/main.scss` — imports both custom partials around the theme.

## JavaScript

The bundled JavaScript is ready to use. After editing JavaScript sources, run
`npm install` and `npm run build:js` to regenerate the bundle and source map.
