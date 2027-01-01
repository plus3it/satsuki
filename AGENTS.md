# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

Satsuki is a Python package and command-line tool (`satsuki`, entry point `satsuki.cli:main`) that manages GitHub releases and release assets. It creates, updates, and deletes releases, tags, and assets through the GitHub API (PyGithub), and it is published to PyPI. It reads options from the command line or from `SATS_*` environment variables.

This repository is a library plus CLI. The code is in `satsuki/`. It has no Terraform, Docker image build, or reusable workflows.

### What not to run

Running `satsuki` against a real repository changes real GitHub releases, tags, and assets, and `--force` and `--include-tag` delete them. A person runs it, with their own token. The tests don't need a token, so an agent has no reason to run it.

Don't publish. `release.yml` publishes to PyPI after a merge to `master`; a person merges.

### Checks you can run

- `make lint`: the tardigrade-ci lint targets. Pylint needs the package importable (`github` and `satsuki`), so CI runs `make satsuki/install/dev` before `lint`. Install the requirements and run that target first, or set `PYTHONPATH=$PWD`.
- `make satsuki/install/dev`: runs `pip install --editable .` (changes the local Python environment; the lint workflow runs it before `lint`).
- `pytest tests/`: the unit tests, after the requirements are installed.

### Files

- `satsuki/__init__.py` — `Arguments`, `ReleaseMgr`, and `__version__`
- `satsuki/cli.py` — the click command and its options
- `satsuki/logging.conf` — logging configuration, loaded when the package is imported
- `requirements/` — pinned requirements; `test.txt` includes `install.txt` and `pip.txt`
- `tests/gravitybee-info.json`, `tests/sha_hash_test.txt` — fixtures used by `tests/test_satsuki.py`
- `Makefile` — includes tardigrade-ci and adds only `satsuki/install/dev`

### Testing

`tests/test_satsuki.py` has unit tests. They use dummy tokens and mock `Arguments.get_repo`; they don't call GitHub. Run them the way `.github/workflows/build.yml` does:

1. `python -m pip install -r requirements/test.txt`
2. `python -m build`
3. `python -m pip install ./dist/satsuki-*.whl`
4. `pytest tests/`

Also run `make lint`.

### CI/CD

- `build.yml` ("Build and test"): runs on pull requests to `master`, pushes to `master`, and `workflow_dispatch`. On `ubuntu-latest` and `windows-latest` with Python 3.12, it installs `requirements/test.txt`, builds the package, installs the wheel, and runs `pytest tests/`. On `ubuntu-latest` it uploads `dist/` as the `dists` artifact.
- `lint.yml` ("Run lint and static analysis checks"): runs on pull requests. It calls the reusable `lint.yml` in plus3it/actions-workflows, which runs `make docker/run` with the target `install/pip_requirements/requirements/test.txt satsuki/install/dev lint`, and runs actionlint.
- `release.yml` ("Release version and publish package"): runs when "Build and test" completes. If the run succeeded, it downloads the `dists` artifact. If the run was not for a pull request and was on the default branch, it calls the `release` action in plus3it/actions-workflows, then publishes `dist/*` to PyPI with `pypa/gh-action-pypi-publish` when a release was created.

### Releases

- `.bumpversion.cfg` sets `commit = False` and `tag = False`. `make bumpversion/patch` (or `minor` or `major`) only edits files: `.bumpversion.cfg`, `setup.cfg`, and `satsuki/__init__.py`. Commit the result yourself, in the same pull request.
- The `release` action in plus3it/actions-workflows creates a release and tag named with `current_version` from `.bumpversion.cfg`, only when it differs from the latest tag. Tags are bare versions with no `v` prefix (for example `0.1.85`).
- There is no `CHANGELOG.md`. Skip the changelog step in "Before you finish".
