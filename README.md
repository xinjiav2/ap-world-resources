# AP World Resources

A multi-page AP World History study companion based on the class resource document. Jekyll 4 builds the site from Markdown pages, shared Liquid layouts, and the navigation in `_config.yml`. Only the term browser and section grid need JavaScript.

## Pages

- `/` — study directory
- `/course/` — course documents, Canvas information and calendar
- `/notes/` — note guides, textbook access and advice
- `/maps/` — class and unit maps
- `/units/` — chapter mapping and section workload grid
- `/exams/` — format comparison and individual guides at `/exams/mc/`, `/exams/leq/`, `/exams/dbq/` and `/exams/saq/`
- `/assignments/` — Canvas assignments, PEDITs and review materials
- `/key-terms/` — searchable terms for chapters 1–12 and technology tables
- `/timeline/` — dates by period and Quizlet flashcards
- `/vocab/` — vocabulary definitions
- `/credits/` — contributors and APUSH resources

## Local development

With Ruby and Bundler installed, run from the repository root:

```sh
bundle install
bundle exec jekyll serve
```

Open the address printed by Jekyll (normally `http://localhost:4000/`). For a one-time build into `_site/`, run `bundle exec jekyll build`.

## GitHub Pages

Leave `baseurl: ''` in `_config.yml` for a root site. For a project hosted at `https://user.github.io/<repo-name>/`, set `baseurl: '/<repo-name>'` without a trailing slash. All internal links and assets use that prefix.

GitHub Pages can build the Jekyll source from a branch. To run the same Jekyll 4 build as local development, choose GitHub Actions as the Pages source and use a Jekyll workflow that installs the Gemfile dependencies, runs `bundle exec jekyll build` and deploys `_site/`. The built-in branch builder may use a different Jekyll version. Do not add `.nojekyll` to the source.
