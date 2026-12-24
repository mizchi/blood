# Changelog

## Unreleased

- `blood-mutate [PATH...]` changes one operator, literal, condition or call at a time in a private
  copy of the workspace and names every change no test noticed.
- `--since REF` keeps to the lines changed since a git revision, `--limit N` samples evenly, and
  `--list` shows the mutants without running them.
- `--test TARGET` picks the tests, `--timeout SEC` bounds each one, and `--json` writes the report
  for scripts.
