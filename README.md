# ArtieCLI

Command line interface for a running Artie.

`artie-cli` talks to an Artie's services directly. It is used for automated testing
of the micro-services, and for poking at hardware from a shell on the controller node.

Artie CLI isn't on PyPI yet, so install it and the ArDK libraries it needs from source:

```bash
pip install "artie-util @ git+https://github.com/ArtieBots/ArDK.git#subdirectory=libraries/artie-util" \
            "artie-service-client @ git+https://github.com/ArtieBots/ArDK.git#subdirectory=libraries/artie-service-client" \
            "artie-tooling @ git+https://github.com/ArtieBots/ArDK.git#subdirectory=libraries/artie-tooling" \
            "artie-i2c @ git+https://github.com/ArtieBots/ArDK.git#subdirectory=libraries/artie-i2c" \
            "artiecli @ git+https://github.com/ArtieBots/ArtieCLI.git"
artie-cli help
```

## About Artie

The Artie Project is an open source developmental robotics platform, research effort, and reference robot.
The documentation, the getting started guide, and the architecture overview live in the main
repository: https://github.com/ArtieBots/Artie

This repo contains a CLI. This program is meant to be used for debugging and low-level testing of an
Artie Framework robot to ensure it is functioning properly.
It isn't the main way you should be interacting with an Artie robot.

## Installing

(For development)

On Ubuntu, you may have to use this command:

```bash
DEB_PYTHON_INSTALL_LAYOUT=deb_system pip install --user .
```

See [this issue](https://github.com/pypa/setuptools/issues/3269#issuecomment-1254507377) for explanation.

On other systems, you should be able to do this:

```bash
pip install --user .
```

To also build the CAN module's compiled backend, install the `can` extra: `pip install --user .[can]`.

## Using the CLI

Artie's Controller Module comes pre-installed with this CLI program if using a Yocto image.
To use it, plug a USB cable into the UART terminal of Artie's Controller Module enclosure,
then use whatever serial console you want to communicate. The program `artie-cli` should be
available in the Controller Module system's path.

You can also use Artie CLI from your development machine, but it will require authentication
into the Kubernetes cluster (using your Artie Profile if possible). This will be mostly useful
for testing a new feature when contributing to the Artie Framework.

## Software Design Document

### Purpose and non-goals

`artie-cli` is a thin, scriptable client that exercises the public interfaces of a **single**
Artie robot, one command per invocation. It serves two audiences:

1. **Automated tests.** The microservice test suites (run by Artie Tool) use `artie-cli` as
   their client: a command makes one API call and prints one predictable line, which the
   suite asserts on.
2. **On-node debugging.** A developer on a controller node runs `artie-cli` locally to poke
   at hardware and services that the high-level API server does not expose.

It is deliberately **not**: the way users drive Artie (that is Workbench), an install/deploy or
orchestration tool (that is Artie Tool), an interactive shell, or anything that knows about
Kubernetes or Helm. It speaks microservice and hardware interfaces only.

### Process model

Artie CLI commands are one shot. I.e., there is no state. It goes: parse arguments -> resolve the target
Artie -> open one connection -> run one command -> print one line -> exit.
There is no daemon and nothing is cached between runs.

### Code layout

| Path | Responsibility |
|---|---|
| `artiecli/cli.py` | Entrypoint. Builds the argparse tree, discovers modules, resolves the Artie profile, dispatches to a handler. |
| `artiecli/modules/<name>.py` | One file per interface area (`can`, `controller`, `display`, `driver`, `imu`, `mcu`, `service`, `servo`, `status_led`). Each exposes `fill_subparser(parser, parent)` and a set of `_cmd_*` handlers. |
| `artiecli/common.py` | Shared helpers: the RPyC connection wrapper, argument-type coercers, and the two output functions. |

The heavy lifting - HTTP, authentication, retries, the profile schema - lives in ArDK's
`artie-tooling` library (`artie_tooling.api_clients`, `artie_tooling.artie_profile`), as it is shared
with Artie Tool to some degree.

### Module discovery and command grammar

At import time `cli.py` lists `artiecli/modules/`, imports every file, and turns each filename
into a subcommand (`status_led.py` -> `status-led`). Adding a module is therefore just adding a
file that defines `fill_subparser`.

The grammar is three levels: `artie-cli [global options] <module> <command> [command options]`.
A shared `option_parser` holds the global options and is passed as an argparse *parent* into
every module and command subparser, so globals may appear before or after the subcommand:

| Global option | Meaning |
|---|---|
| `--artie-id <name>` | Select the Artie by name (resolves to a profile in the default directory). |
| `--artie-profile <path>` | Select the Artie by an explicit profile file. |
| `--integration-test` | Do not touch a real cluster; talk to a service directly (compose-based suites). |
| `--unit-test` / `--port <p>` | Connect over RPyC to a single service-under-test on `localhost`. |
| `--ipv6` | Use IPv6. |

Each command sets `args.cmd` to its handler; `main()` simply calls `args.cmd(args)`.

### Target selection (Artie Profile)

Every non-local command runs against exactly one Artie, chosen in this order:

1. `--artie-profile <path>`, else
2. `--artie-id <name>` -> `~/.artie/workbench/profiles/<name>.json`, else
3. the sole `*.json` in that directory (error if zero or more than one).

The profile is loaded with `ArtieProfile.load()` and supplies the API-server host/port, the CA
certificate, and credentials or a bearer token. See
[the Artie Profile description](https://github.com/ArtieBots/Artie/blob/main/docs/contributing/development-environment.md#artie-tool-install)
in the main repository, and the
[`artie_profile`](https://github.com/ArtieBots/ArDK/blob/main/libraries/artie-tooling/src/artie_tooling/artie_profile.py)
module in ArDK for the schema. Pure-hardware modules (`can`, `controller`) ignore the profile.

### Transports

A module reaches Artie in one of three ways:

1. **Through the API server (HTTP).** `driver`, `mcu`, `display`, `imu`, `servo`, `status-led`.
   These use a typed client from `artie_tooling.api_clients`, which builds the URL from the
   profile (`<host>-<artie_name>:<port>` normally, `<host>:<port>` under test), attaches auth,
   verifies TLS, and retries.
2. **Directly to a microservice.** `service` uses the RPyC service registry and the pub/sub
   broker directly (host/port from `ARTIE_*` environment variables). The API modules also take
   this path in `--unit-test` mode, connecting over RPyC to `localhost`.
3. **Directly to hardware / node-local daemons.** `can` drives SocketCAN (or a mock TCP
   backend) via `artie-can`; `controller` scans the I²C bus via `artie-i2c` and toggles the
   boot LED over a UNIX socket to the on-node LED daemon. These only work on the controller node.

### Execution modes

| Mode | Behaviour |
|---|---|
| Normal | Resolve the profile and reach the real Artie via the API server. |
| `--integration-test` | Skip the cluster; API clients hit `host:port` from a hand-written profile (`test/integration_test_profile.json`), TLS verification off. |
| `--unit-test` (+ `--port`) | Connect over RPyC to one containerized service-under-test on `localhost`. |

`rpyc`, `requests` and the `artie-*` libraries are hard dependencies. The one optional extra is
`[can]`: `artie-can` is a compiled extension that is not present in every environment, so
`modules/can.py` imports it lazily and it is only pulled in when you ask for `.[can]`.

### Output contract

Commands must print through `common.format_print_result()` or
`common.format_print_status_result()` and nothing else. The format is stable and greppable:

```
(<artie_id>) <module> <command>: <message>
```

Status commands instead print one indented `subsystem: [working|degraded|not_working|unknown]`
line per subsystem. Test suites assert on these strings, so the format is part of the public
interface - changing it is a breaking change.

### Packaging and distribution

The console-script entrypoint is `artie-cli = artiecli.cli:main`. `pyproject.toml` is the only
packaging metadata, and the version comes from the `VERSION` file. The Yocto recipe has to
build it with a PEP 517 class (`inherit python_setuptools_build_meta`, available since Kirkstone)
rather than `setuptools3`, which needed a `setup.py`.

`artie-cli` ships two ways:

- baked into the controller-node Yocto image, for on-node use, and
- as the `artie-cli` Docker image, built `FROM` the ArDK base image (`test/Dockerfile`) for use
  inside test networks. Artie Tool builds it via `.artie/tasks/build-tasks/cli.yaml` as an
  amd64 + arm64 manifest.

You can of course, build it locally yourself too, if you want.

### Testing

This repository's CI only builds the image and checks that the package installs. The suites
that actually drive `artie-cli` live with the components it exercises (ArDK's services,
Artie00's drivers), because the CLI's role is to be the test client for their APIs.

### Known gaps and future direction

- Secret storage and retrieval in `artie_tooling.artie_secrets` is still stubbed (`TODO`), so
  profiles that depend on a stored password or bearer token will not authenticate yet.
- Modules are maintained by hand here. The longer-term idea (see the
  [CLI contribution guide](https://github.com/ArtieBots/ArtieCLI/blob/main/docs/contributing/artie-cli-contributions.md)) is for each
  component to ship its own module and for the CLI to discover them from the hardware config
  and the service broker.
