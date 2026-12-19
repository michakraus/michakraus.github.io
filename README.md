# michakraus.github.io

The index site at <https://michakraus.github.io>: the published research reports and the
software, as a Quarto website. A push to `main` renders it and deploys it to GitHub Pages.

## Add a report

Add an entry to `reports.yml` when a report publishes its first version:

```yaml
- title: "Title of the report"
  path: https://michakraus.github.io/<slug>/
  date: 2027-01-31
  description: "One sentence: the question and the main result."
```

## Add software

Add an entry with `title`, `path` and `description` to `software.yml`.

## Render locally

```bash
quarto preview
```

The content is under CC BY 4.0.
