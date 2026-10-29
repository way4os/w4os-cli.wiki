# OpenSim CLI

The command line to set up and manage OpenSimulator, in bash.

OpenSim CLI is the administration and installation layer around [OpenSimulator](https://opensimulator.org/). OpenSimulator runs the virtual world; this project helps install it, configure grids and simulators, and manage them from the command line.

OpenSimulator is the simulator software itself. OpenSim Engine provides the setup and management rules and performs the underlying work. OpenSim CLI provides the interactive terminal interface, questions, and commands. The CLI does not replace OpenSimulator, it complements it, saving users from editing manually a collection of INI files to complete a basic setup.

## Why use it

A basic OpenSimulator setup can involve creating several configuration files, keeping their values consistent, preparing databases, and arranging files and permissions. The `opensim setup` wizard gathers the answers in one place, validates them, and asks the engine to prepare the setup. It supports a grid, a standalone simulator, or a simulator joining an existing grid, without requiring you to assemble the initial configuration by hand.

OpenSim CLI and other applications within the ecosystem provide grids and simulators with a coherent organization, inspired by that of Linux systems; this avoids mixing executables, configuration files, persistent data, and cache elements together in a single, catch-all directory.

| Data                           | Default location               |
| ------------------------------ | ------------------------------ |
| Configuration                  | `/etc/opensim`                 |
| Persistent state and grid data | `/var/lib/opensim`             |
| Logs                           | `/var/log/opensim`             |
| Core                           | `/usr/share/opensim/0.9.3.0/`  |
| - dev (optional)               | `/usr/share/opensim/unstable/` |
| - custom (optional)            | `/path/to/your/opensim/dir`    |

Each grid and simulator has its own configuration within that layout. The instances run under the configured system account, independently of the administrator who invokes the CLI.

## What it does

- Installs OpenSimulator and its management packages from APT on Debian and Ubuntu, including the required dependencies.
- Sets up grids, standalone worlds, and simulators that join another grid.
- Starts, stops, restarts, enables, disables, and opens the console of instances.
- Lists configured TCP and UDP ports and prints port-mapping or firewall rules for review.
- Checks grid web services and prints web-server snippets.
- Saves and loads IAR inventory and OAR region archives, and backs up configuration, data, and databases.
- Prepares user-cleanup and estate-ban files for review.

Most commands work across multiple configured grids and simulators. See [[Installation]] and [[Managing-Instances]] to get started.

## Installation options

**kickstart** (Debian, Ubuntu, macOS):

Download and execute `kickstart.sh`: it takes charge of downloading and installing the required packages. With `--setup` argument, it will launch the initial setup, ask minimal questions, provide a complete configuration, and start the grid and/or first simulator.

**apt/deb packages** (Debian, Ubuntu)

Add apt.magiiic.com to apt sources and install opensim-cli or indifidual packages:

- opensim-cli - this app, with installs most of the packages below
- opensim - latest stable core version (currently opensim-0.9.3.0)
- opensim-unstable - latest dev core
- modules:
    - opensim-0.9.3.0-gloebit
    - opensim-0.9.3.0-opensimsearch
- opensim-helpers (web helpers for core: search, currency, offline...)
- opensim-engine (what does the magic)
- opensim-rest-php (rest API used by engine)

See [[Installation]] for requirements and commands.

**git clone** (all platforms... supposedly)

```
git clone  https://github.com/GuduleLapointe/opensim-cli
cd opensim-cli
composer update
./kickstart.sh
```

## Detailed documentation

- [[Installation]] — install on Debian, Ubuntu (apt), macOS (scripts + Homebrew)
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
- macOS 13.7.8+.

For command-specific help, run `opensim COMMAND --help`.
