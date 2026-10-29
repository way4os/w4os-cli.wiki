# Troubleshooting

## Installer or APT errors

- Run `./kickstart.sh --help` to check the supported options and defaults.
- Check `apt update` output and confirm the configured APT source is reachable.
- For package installation, run the installer as a user with `sudo` access or as root.
- If a previous package operation was interrupted, repair it with `sudo dpkg --configure -a`, then rerun the installer.

## Setup permission errors

Instance files belong to the `SystemUser` configured in `/etc/opensim/opensim.conf`. The user running setup must be allowed to execute commands as that account. The setup checks this before asking questions.

## Setup or simulator startup errors

- Run `opensim status` to see which instances are enabled and running.
- Run `opensim ports` to inspect configured listeners and their protocols.
- Run `opensim console INSTANCE` to inspect a running simulator console.
- Use `opensim --verbose COMMAND` when more diagnostic output is needed.

For a reproducible report, include the OS/version, the command used, and the relevant error output. Remove passwords, API secrets, and private user data first.
