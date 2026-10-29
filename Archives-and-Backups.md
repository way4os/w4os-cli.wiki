# Archives and backups

## Back up configuration and data

Back up a grid, or a simulator when named:

```bash
opensim backup my-grid
opensim backup my-grid my-grid.welcome --logs --archives --output /srv/backups --keep 7
```

A backup includes configuration, data, and databases. `--logs` and `--archives` add logs and user archives. `--keep N` retains the newest N backups in the series.

## Inventory archives (IAR)

Save an avatar inventory and load it later:

```bash
opensim save iar my-grid my-grid.welcome First Last /path/to/inventory
opensim load iar my-grid my-grid.welcome First Last /path/to/inventory
```

The save command can prompt for the avatar password. `OPENSIM_IAR_PASSWORD` can provide it non-interactively. Add `--merge` to a load when inventory contents should be merged.

## Region archives (OAR)

Save or load a region archive through a running simulator:

```bash
opensim save oar my-grid my-grid.welcome
opensim load oar my-grid my-grid.welcome /path/to/region.oar
```

Without a filename, save creates a timestamped archive in the grid's data area; load uses the newest matching archive there. Use `--merge` when loading should merge with the current region. Run `opensim save --help` or `opensim load --help` for archive-specific options.
