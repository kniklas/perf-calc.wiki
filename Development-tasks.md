Dev tasks

Scope for future pull requests:
- [x] modify DEVELOPMENT.md to catch-up with code (e.g. makefile)
- [x] add to Makefile cleaning cache/temporary files
- [ ] add coveralls support + badge
- [ ] add git hook for linting and unit testing (or other checks to be done locally)

Later:
- [ ] add Python packaging mechanism (is this needed? how app will be run?)
- [ ] add [cache](https://github.com/actions/cache) action to cache artifacts OR
- [ ] add [upload build artifact](https://github.com/actions/upload-artifact) to re-use later by other workflows
- [ ] add Sphinx documentation generation
- [ ] add tag for generic Python package structure
- [ ] add tox testing matrix (build, documentation, different python versions?)

Done:
- [x] add build badge
- [x] add dependabot
- [x] add codeql
