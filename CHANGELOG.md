# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.9] - 2027-01-01

### Changed

- fix(deps): update oci python packages

## [0.3.8] - 2026-12-25

### Changed

- fix(deps): update oci python packages

## [0.3.7] - 2026-12-16

### Changed

- fix(deps): update oci python packages

## [0.3.6] - 2026-12-05

### Changed

- fix(deps): update oci python packages

## [0.3.5] - 2026-11-28

### Changed

- fix(deps): update oci python packages

## [0.3.4] - 2026-11-21

### Changed

- fix(deps): update oci python packages

## [0.3.3] - 2026-11-14

### Changed

- fix(deps): update oci python packages

## [0.3.2] - 2026-10-30

### Changed

- fix(deps): update oci python packages

## [0.3.1] - 2026-10-23

### Changed

- fix(deps): update oci python packages

## [0.3.0] - 2026-10-20

### Changed

- Changed the supported Python floor to 3.13; tox now has py313-py315 envs and CI builds its lint and dependency-resolution matrix from `tox -l`, so both run on every supported interpreter instead of 3.15 only

## [0.2.31] - 2026-10-17

### Changed

- Bumped python to 3.15

## [0.2.30] - 2026-10-17

### Changed

- fix(deps): update oci python packages

## [0.2.29] - 2026-10-17

### Changed

- Bumped renovate to v1.1.2

## [0.2.28] - 2026-10-07

### Changed

- chore(deps): update tnoff/github-workflows reusable workflows to v1.1.0

## [0.2.27] - 2026-10-07

### Changed

- Bumped ubuntu to v26

## [0.2.26] - 2026-10-07

### Changed

- fix(deps): update oci python packages

## [0.2.25] - 2026-10-02

### Changed

- chore(deps): update https://github.com/tnoff/github-workflows digest to b193228

## [0.2.24] - 2026-09-27

### Changed

- chore(deps): update https://github.com/tnoff/github-workflows digest to f6569d2

## [0.2.23] - 2026-09-18

### Changed

- chore(deps): update https://github.com/tnoff/github-workflows digest to 8f11289

## [0.2.22] - 2026-09-14

### Changed

- chore(deps): update https://github.com/tnoff/github-workflows digest to 0d92c3c

## [0.2.21] - 2026-09-09

### Changed

- fix: bridge the bearer-token key mismatch in kubernetes 36.0.0, which silently sent every API call unauthenticated and 401'd all port-forwards
- fix: mirror the bearer token on every refresh, not once at startup — a one-shot copy froze at the first token and 401'd again once it expired
- chore(deps): update https://github.com/tnoff/github-workflows digest to 8579e03

## [0.2.18] - 2026-08-21

### Changed

- chore(deps): update https://gitlab.com/tnoff-projects/github-workflows digest to c33d172

## [0.2.17] - 2026-08-14

### Changed

- chore(deps): update https://gitlab.com/tnoff-projects/github-workflows digest to 9530be0

## [0.2.16] - 2026-08-14

### Changed

- fix(deps): update oci python packages

## [0.2.15] - 2026-08-07

### Changed

- chore(deps): update https://gitlab.com/tnoff-projects/github-workflows digest to f67fcdc

## [0.2.14] - 2026-08-07

### Changed

- fix(deps): update oci python packages

## [0.2.13] - 2026-08-01

### Changed

- fix(deps): pin kubernetes to 36.0.0 to resolve the oci-cli PyYAML conflict that broke `pip install`

## [0.2.12] - 2026-07-31

### Changed

- chore(deps): update https://gitlab.com/tnoff-projects/github-workflows digest to 21573c9

## [0.2.11] - 2026-07-31

### Changed

- fix(deps): update oci python packages

## [0.2.10] - 2026-07-24

### Changed

- chore(deps): update https://gitlab.com/tnoff-projects/github-workflows digest to 618e175

## [0.2.9] - 2026-07-24

### Changed

- fix(deps): update oci python packages

## [0.2.8] - 2026-07-17

### Changed

- Bumped kubernetes to v36.0.3

## [0.2.7] - 2026-07-17

### Changed

- fix(deps): update oci python packages

## [0.2.6] - 2026-07-10

### Changed

- Bumped kubernetes to v36

## [0.2.5] - 2026-07-10

### Changed

- fix(deps): update oci python packages

## [0.2.4] - 2026-07-03

### Changed

- Bumped oci to v2.181.0

## [0.2.3] - 2026-07-03

### Changed

- chore(deps): update https://gitlab.com/tnoff-projects/github-workflows digest to 61f9268

## [0.2.2] - 2026-06-29

### Changed

- chore(deps): update python docker tag to v3.14

## [0.2.1] - 2026-06-28

### Changed

- chore(deps): update https://gitlab.com/tnoff-projects/github-workflows digest to c3e8e55

## [0.2.0] - 2026-06-25

### Added

- Managed port-forwards: the daemon can now hold local port-forwards to
  in-cluster workloads alongside the API relay, configured with indexed
  `PORT_FORWARD_<n>` env vars (`<namespace>/<kind>/<name>:<localPort>:<remotePort>`).
  Forwarding is done in-process via the Kubernetes Python client — no `kubectl`
  subprocess — and each local port is bound for the daemon's life, reconnecting
  to a fresh pod per connection so it self-heals across pod restarts and tunnel
  rotations (no more manual `kubectl port-forward` re-runs). Adds `kubernetes`
  and `oci-cli` dependencies (the kubeconfig exec-plugin shells out to the `oci`
  CLI for a token; the daemon prepends its venv `bin` to `PATH` so it resolves
  under `systemd` too); new `KUBECONFIG` / `KUBE_CONTEXT` knobs.

## [0.1.0] - 2026-06-21

### Added

- `rotate_session.py` — self-rotating OCI bastion port-forward to a private OKE
  API server: a fixed local relay on `127.0.0.1:6443` with the bastion session +
  SSH tunnel rotating underneath it before each hard-TTL expiry.
- `rotate-session.service` / `rotate_session.env.example` — `systemd --user` unit
  and config template for running it unattended.
- pip packaging (`pyproject.toml`) with the `oci-bastion-keepalive` console
  script, and Renovate + auto-tagging CI.
