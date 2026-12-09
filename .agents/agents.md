# ArtieCLI – Agent Guidelines

## Overview

`ArtieCLI` provides a command‑line interface for interacting with a running Artie robot.
It is primarily used for low‑level testing, debugging, and automated integration tests.

## Key Components

- `artiecli/cli.py` - entry point for the `artie-cli` command.
- `artiecli/modules/` - modules that speak to individual services (CAN, MCU, display, etc.).
- `pyproject.toml` - packaging metadata (the version is read from `VERSION`).
- Releases reach PyPI only through CI: push a tag `v<version>` matching `VERSION`. See
  https://github.com/ArtieBots/ArDK/blob/main/docs/contributing/publishing-to-pypi.md. Never upload by hand.

## Typical Usage

```bash
# Not on PyPI yet: install from source, as the README shows.
artie-cli --help          # show commands
artie-cli status          # query robot status
artie-cli servo set ...   # e.g., control a servo
```

## Artie Profiles

An **Artie Profile** is a per‑robot record that tells the tooling *which* Artie to talk to and how
to authenticate. It is the `ArtieProfile` dataclass in `artie_tooling.artie_profile` (ArDK's
`artie-tooling` library), holding `artie_name`, `controller_node_ip`, `hardware_config`,
`credentials`, `k3s_info`, and `api_server_info` (host, port, CA cert, bearer token).

- **Storage:** non‑secret fields are saved as JSON at `~/.artie/workbench/profiles/<artie_name>.json`;
  secrets (passwords, tokens, cert) are stripped on `save()` and pushed to the OS credential store
  via `artie_secrets` (currently stubbed/TODO).
- **Who creates them:** Artie Workbench's "New Artie" wizard (it shells out to Artie Tool to install
  the cluster and read back the hardware config). Minimal ones can be hand‑written for tests — see
  `test/integration_test_profile.json`.
- **How the CLI uses one:** every command resolves exactly one profile — `--artie-profile <path>`,
  else `--artie-id <name>` (→ default dir), else the single profile in the default dir (error on
  0 or >1). It is `ArtieProfile.load()`ed and passed to each module's API client, which uses
  `api_server_info` for the endpoint/TLS and `credentials`/`bearer_token` for auth. In
  `--integration-test` mode the cluster is skipped and the API host is used verbatim.

## Development & Testing

- Unit tests live in `test/` and are run with `pytest`.
- Integration test profiles are defined in `test/integration_test_profile.json`.
- Use the `--remote` extra to enable communication with a live Kubernetes cluster.

## Contribution Guidelines

- Follow the style/design guidelines in `docs/contributing/artie-cli-contributions.md`.
- Keep the public API stable; changes to module signatures require a version bump.
- There is a 1:1 correspondance between updates to microservice APIs and updates to ArtieCLI,
  and this is what keeps the Artie Framework stable - ArtieCLI exercises the APIs in test tasks
  launched by means of CI and Artie Tool.
