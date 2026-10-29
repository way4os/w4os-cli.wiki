# OpenSim CLI

OpenSim CLI is the administration and installation layer around [OpenSimulator](https://opensimulator.org/). OpenSimulator runs the virtual world; this project helps install it, configure grids and simulators, and manage them from the command line.

## Why use it

A basic OpenSimulator setup can involve creating several configuration files, keeping their values consistent, preparing databases, and arranging files and permissions. The `opensim setup` wizard gathers the answers in one place, validates them, and asks the engine to prepare the setup. It supports a grid, a standalone simulator, or a simulator joining an existing grid, without requiring you to assemble the initial configuration by hand.

The CLI also gives grids and simulators a consistent Linux system layout instead of scattering configuration and mutable data through a checkout or a user's home directory:

| Data | Default location |
| --- | --- |
| Configuration | `/etc/opensim` |
| Persistent state and grid data | `/var/lib/opensim` |
| Logs | `/var/log/opensim` |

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

## How the projects fit together

OpenSimulator is the simulator software itself. OpenSim Engine provides the setup and management rules and performs the underlying work. OpenSim CLI provides the interactive terminal interface, questions, and commands. The CLI does not replace OpenSimulator or require users to edit a collection of INI files to complete a basic setup.

## Installation options

On Debian and Ubuntu, install the published APT packages or use `kickstart.sh` for a guided installation, including an optional SSH target. The package installation follows the Linux system layout described above. See [[Installation]] for requirements and commands.

The CLI can also run from a source checkout on macOS. The automated package installer currently targets Debian and Ubuntu.

## Pages

- [[Installation]] — install on Debian or Ubuntu, locally or over SSH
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

Supported and tested systems: Debian 12/13, Ubuntu 24.04/26.04, and macOS 13.7.8+.

For command-specific help, run `opensim COMMAND --help`.
