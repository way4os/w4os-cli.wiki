# Ports and firewall

List the listeners configured for all instances, including protocol, purpose, and access category:

```bash
opensim ports
```

Limit the output to one grid or simulator by naming it:

```bash
opensim ports my-grid
```

Print container runtime port mappings:

```bash
opensim ports --publish
```

Print UFW rules for public listeners and comments for private/console listeners:

```bash
opensim ports --ufw
```

Use `--private-address ADDRESS` to bind private and console listeners to a specific private address; the default is `127.0.0.1`:

```bash
opensim ports --ufw --private-address 192.168.1.10
```

These commands report or print rules; they do not apply firewall changes. Review the output, then configure the host firewall and any upstream router or provider firewall separately. Keep console ports restricted to trusted management hosts.
