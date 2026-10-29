# OpenSim CLI

The command line to set up and manage OpenSimulator, in bash.

`opensim-cli` installs and manages OpenSimulator from the terminal. It asks setup questions and presents results; the OpenSim engine performs the underlying work.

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
- Root access or `sudo`
- `ssh` and `scp` for remote installation
- `dialog` is optional; plain terminal prompts are supported

Supported and tested systems: Debian 12/13, Ubuntu 24.04/26.04, and macOS 13.7.8+.

For command-specific help, run `opensim COMMAND --help`.
