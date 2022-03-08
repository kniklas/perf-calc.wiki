# Dev tasks

Scope for future pull requests:
- [x] add yaml listing config and remove not required stuff
- [ ] add git hook for linting and unit testing (or other checks to be done locally) - check: https://mitelman.engineering/posts/python-best-practice/automating-python-best-practices-for-a-new-project/#how-to-install-and-use-pre-commit and https://github.com/pre-commit/pre-commit
- [ ] add tag to mark generic Python package structure (first version)

Later:
- [ ] add Python packaging mechanism (is this needed? how app will be run?)
- [ ] add [cache](https://github.com/actions/cache) action to cache artifacts OR
- [ ] add [upload build artifact](https://github.com/actions/upload-artifact) to re-use later by other workflows
- [ ] add Sphinx documentation generation
- [ ] add tox testing matrix (build, documentation, different python versions?)

Asset class:
- [ ] method to validate external identifier (ISIN) -> or separate class / module to handle multiple types of external identifiers

Done:
- [x] add build badge
- [x] add dependabot
- [x] add codeql
- [x] modify DEVELOPMENT.md to catch-up with code (e.g. makefile)
- [x] add to Makefile cleaning cache/temporary files
- [x] add coveralls support + badge

