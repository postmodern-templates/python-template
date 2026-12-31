# Changelog
## 0.1.0 (2026-12-31)

### Features

- initialize project
- scaffold a uv-built Python package for Standard projects (#4)
- publish public GitHub packages to PyPI and TestPyPI (#5)
- add an opt-in cyclopts CLI for Standard projects (#6)
- wait 7 days before uv resolves a new release (#11)
- test the built wheel before publishing it (#12)
- list project URLs in pyproject.toml for PyPI (#13)
- run pytest in strict mode with warnings as errors (#14)
- measure branch coverage and summarize it in PR Validation (#15)
- annotate failing tests on the PR diff in GitHub Actions (#16)
- audit uv.lock's packages in the monthly health check (#17)
- add an opt-in reviewer for each PyPI publish (#19)
- test each direct dependency's lowest allowed version (#21)
- test free-threaded Python at the level pyproject.toml declares (#20)
- add an opt-in API reference page built with mkdocstrings (#22)
- lint with repo-template's wider Ruff rule set (#23)
- add an integration test for the Python package's CI (#25)
- add an on-demand integration test for TestPyPI publishing (#26)
