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
  news.yml             Dated news, newest first (home shows the first five)
  publications.yml     Papers, grouped by `status:` accepted / review / preparation
  articles.yml         Non-refereed writing
  research.yml         The four research themes and their card art
  experience.yml       Positions held
  education.yml        Degrees
  projects.yml         Projects, grouped
  talks.yml            tutorials / invited / contributed
  teaching.yml         Courses taught
  awards.yml           Awards and ranks
  service.yml          Committees and reviewing
  conferences.yml      Conferences and schools attended
  skills.yml           Technical skills
  coursework.yml       Coursework by area
  highlights.yml       Home-page photo strip (empty = section hidden)
_includes/             head, header, footer, social row, publication list
_layouts/              default.html, page.html
assets/css/style.css   All styling, light and dark
assets/img/themes/     The four research illustrations (SVG)
index.html             Home
research.html          Research, publications, projects, full news archive
teaching.html          Tutorials, teaching, talks, awards, skills
```

## Common edits

**Add a publication.** Open `_data/publications.yml` and copy an existing block.
`status:` decides which heading it appears under. Add `url:`, `pdf:`, `code:` or
`slides:` and the buttons appear by themselves.

**Add news.** Put a new entry at the top of `_data/news.yml`. Inline HTML works
in the `text:` field, so links and `<strong>` are fine.

**Turn on the photo strip.** Drop images into `assets/img/highlights/`, then
uncomment the entries in `_data/highlights.yml`.

**Add a Google Scholar or ORCID link.** Fill in `scholar:` or `orcid:` under
`author:` in `_config.yml`. The icons are hidden while those fields are blank.

**Give a project a thumbnail.** Add `image: /assets/img/projects/whatever.png`
to its entry in `_data/projects.yml` and the layout switches to a two-column
card.

## Running it locally

```sh
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000/sk-portfolio/>.

## Notes

- The four SVGs in `assets/img/themes/` are original line drawings and adapt to
  dark mode on their own. Replace any of them with a figure from a paper by
  pointing `image:` in `_data/research.yml` somewhere else.
- The whole site responds to `prefers-color-scheme`, so it has a dark mode
  without a toggle.
- `assets/profile.jpg` is the compressed portrait. The original 10 MB PNG was
  removed; keep large originals out of the repo.
