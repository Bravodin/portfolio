# Changelog

Notable changes to TRACE (manuelbravo.com.br). Versions follow `<Version>` in `Directory.Build.props`.
Earlier releases are in the git history (`chore(release): vX.Y.Z` commits).

## 1.3.1 — 2026-12-03

### Fixed

- CI/CD: the GitHub repository was renamed from `Bravodin/portifolio_bravo` to `Bravodin/portfolio`, and Azure Pipelines
  could no longer fetch `azure-pipelines.yml` (GitHub answered `301 Moved Permanently`). The pipeline's source and
  trigger now point to the renamed repository. No code change.
