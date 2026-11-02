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
| Selected and other publications | `_data/publications.yml` |
| Projects | `_data/projects.yml` |
| Past students and their next steps | `_data/students.yml` |
| About / Beyond research prose | `index.html` |
| Photo and social link pills | `_config.yml` (`author:` `avatar` and `links`) |
| Section anchors in the header nav | `_data/navigation.yml` |

Each publication's author string is rendered with the site author's name
emphasized automatically; the name to match is `author_highlight` in `_config.yml`.

Publications appear in two groups: Selected Publications and Other Publications.
Set `group: selected` for a featured paper. Entries without `group` default to
Other Publications. Technical blogs and reports marked `group: writing` are
retained in the data file and omitted from the homepage. Each visible group
preserves the order in `_data/publications.yml`; curate selected papers manually
and keep other publications newest first.
Other Publications is collapsed by default; visitors can expand its heading to
view the full list.

Each publication can have an `image`: the paper's teaser figure as a WebP in
`assets/images/pubs/`, with white margins trimmed and at most 1200px wide. Any
aspect ratio works. On wider screens its frame stretches to the height of the
entry's text and the figure is scaled to fit; on phones the frame is 2:1.
Entries without one show a title card with the paper's short name instead.

Each past student has a `name` and optional `graduation_year` (undergraduate
class year), `graduation_expected` (true for an expected graduation), `years`
(mentoring period), `url` (personal website), and `destination` (e.g.
`Ph.D., University` or `Engineer, Company`). The list displays only names and
destinations; leave `destination` blank for students who have not graduated.
Destinations are also hidden when `graduation_expected` is true. Graduation years
are used only for sorting, and `berkeley_status` is retained only for reference.

Add, edit, or remove entries in `_data/students.yml`; the file includes a
commented example. The homepage sorts by undergraduate graduation year, newest
first, then alphabetically within each year. Entries without a confirmed year
appear last. A student's LinkedIn undergraduate education end year can be used
as their class year; mark future end years as expected. The roster reflects the
author's mentoring list. Source links and their verification date are recorded
in YAML comments; leave unconfirmed years, current roles, and next steps blank.

## Theme customizations to preserve when upgrading

- `_layouts/home.html` — renders the single-page profile; no post listing, no
  archive page title, and no author sidebar (the photo and links are in the intro).
- `_includes/head/custom.html` — loads Inter, Source Serif 4, and JetBrains Mono
  from Google Fonts.
- `_includes/footer.html` — no social links or feed; copyright uses the author's name.
- `_includes/home/` — the social links, news, publications, projects, and students
  section templates.
- `_sass/custom/_variables.scss` — overrides the theme's `!default` variables and
  defines the site's palette (Berkeley Blue, California Gold accents) and column width.
- `_sass/custom/_site.scss` — styles for the masthead, homepage sections, and footer.
- `assets/css/main.scss` — imports both custom partials around the theme.

## JavaScript

The bundled JavaScript is ready to use. After editing JavaScript sources, run
`npm install` and `npm run build:js` to regenerate the bundle and source map.
