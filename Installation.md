## Debian or Ubuntu

Download the installer, then run it. The installer installs the OpenSim packages and their dependencies; setup starts only when requested.

```bash
curl -fsSL https://raw.githubusercontent.com/way4os/w4os-cli/charm-dev/kickstart.sh -o kickstart.sh
chmod +x kickstart.sh
./kickstart.sh --setup
```

Omit `--setup` to install without creating a grid or simulator yet. You can run `opensim setup` later. The installer requests administrator privileges when package installation requires them.

The one-command alternative installs packages only:

```bash
curl -fsSL https://raw.githubusercontent.com/way4os/w4os-cli/charm-dev/kickstart.sh | sudo bash
```

## Install on another server over SSH

Run the downloaded installer from a local file so it can copy itself to the target:

```bash
./kickstart.sh --remote root@server --setup
```

The local machine needs `ssh` and `scp`; the target needs reachable SSH access and administrator privileges for package installation.

## Install packages directly

If the Magiiic APT repository is already configured:

```bash
sudo apt install opensim-kit
opensim setup
```

`opensim-kit` brings the latest core and its essential modules, the command line (`w4os-cli`), the engine (`w4os-engine`), the website of a grid with its helpers (`w4os-site`) and a database server. For the command line and the engine alone: `sudo apt install --no-install-recommends w4os-cli`.

## Options

- `--yes`: accept installer defaults without confirmation
- `--cleanup`: remove an existing OpenSim installation first; the installer asks before proceeding
- `--setup`: run the setup wizard after installation
- `--dependencies`: install the installer's own dependencies
- `--mariadb` or `--mysql`: choose the SQL server to install/configure
- `--dotnet`: install the .NET runtime without installing OpenSim packages
- `--opensim`: install OpenSim and its management packages
- `--config FILE`: prefill setup from a JSON answer file
- `--region-config FILE`: stage setup from an existing `Region.ini`

Run `./kickstart.sh --help` for the current full option and environment-variable list.

## macOS

The CLI can run from a source checkout on macOS. The automated package installer currently targets Debian and Ubuntu; Homebrew installation is not yet supported.
