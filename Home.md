# OpenSim CLI

The command line to set up and manage OpenSimulator, in bash.

OpenSim CLI is the installation and administration layer around [OpenSimulator](https://opensimulator.org/). OpenSimulator runs the virtual world; this project helps install it, configure grids and simulators, and manage them from the command line.

OpenSimulator is the simulator software itself. OpenSim Engine provides the setup and management rules and performs the underlying work. OpenSim CLI provides the interactive terminal interface, questions, and commands. It complements OpenSimulator: a basic setup does not require manually editing a collection of INI files.

## Why use it

A basic OpenSimulator setup can involve creating several configuration files, keeping their values consistent, preparing databases, and arranging files and permissions. The `opensim setup` wizard gathers the answers in one place, validates them, and asks the engine to prepare the setup. It supports a grid, a standalone simulator, or a simulator joining an existing grid.

The package installation keeps software separate from configuration and writable data, following the usual Linux filesystem layout. The OpenSimulator core lives under `/usr/share`; configuration, persistent data, logs, and caches each have their own location instead of sharing one catch-all directory.

| Data | Default location |
| --- | --- |
| Configuration | `/etc/opensim` |
| Persistent state | `/var/lib/opensim` |
| Grid and simulator data | `/var/lib/opensim/data` |
| Logs | `/var/log/opensim` |
| Cache | `/var/cache/opensim` |
| Stable core | `/usr/share/opensim/0.9.3.0/` |
| Development core (optional) | `/usr/share/opensim/unstable/` |
| Custom core (optional) | `/path/to/your/opensim/dir` |

Each grid and simulator has its own configuration within this layout. Instances run under the configured system account, independently of the administrator who invokes the CLI.

## What it does

- Installs OpenSimulator and its management packages from APT on Debian and Ubuntu, including their dependencies.
- Sets up grids, standalone worlds, and simulators that join another grid.
- Starts, stops, restarts, enables, disables, and opens the console of instances.
- Lists configured TCP and UDP ports and prints port-mapping or firewall rules for review.
- Checks grid web services and prints web-server snippets.
- Saves and loads IAR inventory and OAR region archives, and backs up configuration, data, and databases.
- Prepares user-cleanup and estate-ban files for review.

Most commands work across multiple configured grids and simulators. See [[Installation]] and [[Managing-Instances]] to get started.

## Installation options

**Kickstart** (Debian and Ubuntu)

On Debian and Ubuntu, `kickstart.sh` installs the OpenSim APT packages and their dependencies. With `--setup`, it runs the initial setup wizard. The package installer targets Debian and Ubuntu; on macOS, use a source checkout and Homebrew for the CLI prerequisites.

**APT packages** (Debian and Ubuntu)

After configuring the Magiiic APT source, install the full set with:

```bash
sudo apt install opensim opensim-cli opensim-helpers
```

The packages can also be installed individually:

- `opensim-cli` — terminal interface; pulls in OpenSim Engine and the REST PHP library it uses.
- `opensim` — selector for the latest stable core (currently `opensim-0.9.3.0`).
- `opensim-unstable` — development core, when the unstable component is enabled.
- `opensim-helpers` — web helpers for search, currency, offline messages, and related services.
- `opensim-0.9.3.0-gloebit`, `opensim-0.9.3.0-opensimsearch` — optional core modules.

See [[Installation]] for repository setup, requirements, and commands.

**Source checkout**

```bash
git clone https://github.com/GuduleLapointe/opensim-cli.git
cd opensim-cli
composer install
```

From a checkout, the CLI runs from the cloned project. On Debian and Ubuntu, `./kickstart.sh` also installs the OpenSim packages; on macOS, install the CLI prerequisites with Homebrew. See [[Installation]] for platform-specific steps.

## Detailed documentation

- [[Installation]] — install on Debian, Ubuntu (APT), and macOS
- [[First-Setup]] — create a grid, standalone, or simulator setup
- [[Managing-Instances]] — start, stop, inspect, and configure instances
- [[Ports-and-Firewall]] — inspect listeners and prepare firewall rules
- [[Archives-and-Backups]] — save and restore IAR/OAR archives and backups
- [[Troubleshooting]] — requirements, permissions, and useful diagnostics

## Requirements

- Bash 5+
- PHP CLI 8.2+ with cURL, intl, mbstring, MySQL, and XML extensions
- `jq`
- MySQL or MariaDB server and client
- Root access or `sudo` for package installation
- `ssh` and `scp` for remote installation
- `dialog` is optional; plain terminal prompts are supported

Supported and tested systems:

- Debian 12/13
- Ubuntu 24.04/26.04
- macOS 13.7.8+

For command-specific help, run `opensim COMMAND --help`.
