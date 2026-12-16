# Contributing

This repository is canonical on GitHub. Please open pull requests and file
issues here:

**https://github.com/tnoff/oci-bastion-keepalive**

The GitLab project at `tnoff-projects/oci-bastion-keepalive`
is frozen and kept for history only. Merge requests opened there will not
be seen.

## CI and releases

Three workflow files in `.github/workflows/`, plus the fleet failure notifier:

- `ci.yml` runs on pull requests; the `CI result` job is the one the branch ruleset requires. The lint and
  dependency-resolve jobs (one per interpreter in `tox.ini`) run when `rotate_session.py`, `pyproject.toml`,
  `tox.ini`, `.pylintrc` or `.github/` change; spellcheck when `README.md`, `.spellcheck/` or `.github/` change;
  the workflow contracts check when `.github/` changes. The secret scan always runs.
- `cd.yml` runs on pushes to `main`. A push that changes `VERSION` is a release: one job folds the changelog
  fragments, tags, creates the GitHub release and asks fleet-mirror to mirror the repo (every push is mirrored).
  The docs are published when `docs/`, `mkdocs.yml`, `catalog-info.yaml` or the root `README.md` (symlinked into `docs/`) changed.
- `scheduled.yml` runs weekly, and by hand from the Actions tab: Renovate, stale-branch pruning, and lint plus a
  dry-run dependency resolve on every interpreter. A manual run does Renovate only, unless you tick branch
  cleanup or set `tox`.

Renovate updates that only touch CI (actions, workflow pins) arrive as one `test-` PR that cuts no release;
runtime dependency updates (`renovate/dev-*`) bump `VERSION` and write their own changelog fragment.
