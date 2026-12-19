# Changelog

All notable changes to the index site are documented in this file. The site has no releases;
entries are dated, newest first.

## 2026-12-19

### Added

- The site: a home page with the recent reports and the software, a page that lists every report
  from `reports.yml`, and a page that lists the software from `software.yml`.
- The software entries Research Harness, quarto-report, and the example repositories of the
  papers on SPARK methods and on symplectic Runge–Kutta methods for degenerate Lagrangian systems.
- `publish.yml`, which renders the site and deploys it to GitHub Pages on every push to `main`.
- The section "Research Projects", from `projects.yml`: ParticleRemapping.jl,
  VlasovReductionBenchmark.jl, ReducedPrecision.jl and SolverBenchmark.jl.
- The section "Paper companions", from `papers.yml`: the repositories of the papers on symplectic
  Runge–Kutta methods and on SPARK methods for degenerate Lagrangian systems, and on degenerate
  variational integrators.

### Changed

- The paper repositories move from the software list to "Paper companions"; the software list
  holds ResearchHarness, linked to its repository. quarto-report is no longer listed.
- The introductory sentence of the reports section is removed.
- The reports section of the home page has a new sentence: the reports are AI-assisted, on
  topics tangential to the author's research, and shared in case they spark ideas elsewhere.
- The site renders only the `.qmd` pages, so `CHANGELOG.md` is no longer a page of the site.
- The paper companions carry the titles of their papers and link to their documentation sites,
  which hold the plots.
- The menu names the two new sections "Projects" and "Papers"; their pages keep the full titles.
- ParticleRemapping.jl, ReducedPrecision.jl, SolverBenchmark.jl and ResearchHarness link to their
  documentation sites. VlasovReductionBenchmark.jl has none and links to its repository.
