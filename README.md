# crmsndu.github.io

Source for [Zheng Du's homepage](https://crmsndu.github.io), built with Jekyll and served by GitHub Pages. Pushing to `main` publishes the site.

## Where things live

| To change… | Edit… |
| --- | --- |
| Bio, news, honors, education | `_pages/about.md` |
| Publications | `_data/publications.yml` (the file explains the fields) |
| Name, photo, sidebar links, search-engine description | `_config.yml` |
| Top menu | `_data/navigation.yml` |
| Colors, fonts, spacing, dark mode | `_sass/_custom.scss` |
| Favicon / app icons | `images/favicon*`, `images/apple-touch-icon.png`, `images/android-chrome-*` |

A few conventions used in `_pages/about.md`:

- A section heading such as `## 🔥 News {#news}` gets the id `news`, which is what the top menu links to (`/#news`).
- A list preceded by `{: .timeline}` is shown with its dates in a left-hand column. Each item starts with the date in italics: `- *2026.11* Something happened.` Use `{: .timeline .timeline--wide}` for date ranges.
- The sidebar photo is `images/avatar.jpg`, a small square crop. To change it, save a square image of roughly 560×560 px under that name (large originals slow the page down).

## Preview locally

1. Install Ruby and Bundler (see the [Jekyll installation guide](https://jekyllrb.com/docs/installation/)).
1. Run `bundle install` once, then `bash run_server.sh`.
1. Open http://127.0.0.1:4000. The page reloads when files change (restart the server after editing `_config.yml`).

## Optional features

- **Google Scholar citation counts**: add a `GOOGLE_SCHOLAR_ID` repository secret, enable the "Get Citation Data" workflow under the Actions tab, then set `google_scholar_stats: true` in `_config.yml`. Citation counts can then be shown with `<span class='show_paper_citations' data='PAPER_ID'></span>`.
- **Math**: set `mathjax: true` in `_config.yml` to load MathJax.
- **Analytics**: set `google_analytics_id` in `_config.yml`.

## Credits

Based on the [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io) template by RayeRen (MIT License, see `LICENSE`), which builds on [minimal-mistakes](https://github.com/mmistakes/minimal-mistakes) and [academicpages](https://github.com/academicpages/academicpages.github.io) and includes Font Awesome (SIL OFL 1.1 / MIT). See the template's repository for its full documentation.
