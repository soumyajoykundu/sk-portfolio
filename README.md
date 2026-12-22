# sk-portfolio

Personal academic site for Soumyajoy Kundu. Jekyll, hosted on GitHub Pages.

Live at <https://soumyajoykundu.github.io/sk-portfolio/>

## How it is put together

Almost nothing on this site is written in HTML. The content lives in YAML files
under `_data/`, and the page templates loop over them. To add a paper, edit
`_data/publications.yml`. To add a news line, edit `_data/news.yml`. Nothing
else needs touching.

```
_config.yml            Name, email, CV path, nav, social links
_data/                 All site content
  news.yml             Dated news, newest first (home shows the first six)
  publications.yml     Papers, grouped by `status:` accepted / review / preparation
  articles.yml         Non-refereed writing
  research.yml         The four research themes and which drawing each uses
  experience.yml       Positions held
  education.yml        Degrees
  projects.yml         Five selected projects (flat list, `tags:` per entry)
  talks.yml            tutorials / invited / contributed
  teaching.yml         Courses taught
  awards.yml           Awards and ranks
  service.yml          Committees and reviewing
  conferences.yml      Conferences and schools attended
  skills.yml           Technical skills
  coursework.yml       Coursework by area
  highlights.yml       Home-page photo strip (empty = section hidden)
_includes/
  head.html            Meta tags, fonts, the no-flash theme script
  header.html          Masthead, nav, light/dark toggle
  sidebar.html         The sticky profile card
  footer.html
  section-head.html    The numbered §N · LABEL heading
  publication-list.html
  theme-art.html       Picks a research drawing by name
  art/*.svg            The four drawings, inline so they follow the theme
_layouts/              default.html, page.html
assets/css/style.css   All styling, both themes
index.html             Home
research.html          Research, publications, projects, full news archive
teaching.html          Tutorials, teaching, talks, awards, skills
```

## Typography and section numbers

Three faces do three jobs: Instrument Serif for display headings, IBM Plex Sans
for reading, IBM Plex Mono for anything numeric or labelled (dates, ranks,
section numbers, link buttons).

Sections are numbered with a running Liquid counter rather than hard-coded
numbers, so turning the Highlights section on or off never leaves a gap in the
sequence. Add a section with
`{% include section-head.html n=n label="Awards" title="Awards" %}` after
bumping `n`.

## Light and dark

Both themes are first-class. The toggle in the masthead writes your choice to
`localStorage`; with nothing stored the site follows your operating system. All
colours are CSS custom properties defined at the top of `style.css` — change a
value in `:root` for light, and in `:root[data-theme="dark"]` plus the
`prefers-color-scheme` block for dark.

The four research drawings are inline SVG rather than `<img>` files, which is
what lets them pick up the theme colours. Their styling lives in the
"Research illustrations" block near the end of `style.css`.

## Common edits

**Add a publication.** Open `_data/publications.yml` and copy an existing block.
`status:` decides which heading it appears under. Add `url:`, `pdf:`, `code:` or
`slides:` and the buttons appear by themselves.

**Add news.** Put a new entry at the top of `_data/news.yml`. Inline HTML works
in the `text:` field, so links and `<strong>` are fine.

**Turn on the photo strip.** Drop images into `assets/img/highlights/`, then
uncomment the entries in `_data/highlights.yml`.

**Add a Google Scholar or ORCID link.** Fill in `scholar:` or `orcid:` under
`author:` in `_config.yml`. Both the sidebar and footer links are hidden while
those fields are blank.

**Use your own figure for a research theme.** Add
`image: /assets/img/themes/whatever.png` to that theme in `_data/research.yml`
and it replaces the drawing.

**Give a project a thumbnail.** Add `image: /assets/img/projects/whatever.png`
to its entry in `_data/projects.yml` and the layout switches to a two-column
card.

## Running it locally

```sh
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000/sk-portfolio/>.
