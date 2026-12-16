<!-- ndx-ste-mode: description -->
# Sleepi Systemd and Startup Admission

## Systemd Directory and Permission Layout

For always-on Linux hosts, run Sleepi as the `sleepi` system user under systemd.
The system wrapper `scripts/sleepi-system` always passes `--config /etc/sleepi/config.json`.

- **`/opt/sleepi` (`root:root`):** Installed Sleepi runtime directory.
- **`/etc/sleepi/config.json` (`root:sleepi`, mode `0640`):** System configuration (readable by `sleepi`, writable by `root`).
- **`/etc/sleepi/svc/<id>/` (`root:sleepi`, mode `0750`):** Helper scripts (`start.sh`, `stop.sh`, `idle.sh`, `absent.sh`).
- **`/var/lib/sleepi` (`sleepi:sleepi`, mode `0700`):** Durable per-service state outside `/etc/sleepi`.

<!-- ndx-ste-mode: procedure -->
## Revert to Direct Access (Systemd)

1. Stop and disable `sleepi.service`.

```sh
sudo systemctl disable --now sleepi.service
```

2. Make sure Sleepi released its port with `ss -ltnp`.
3. Restore the original application bind address, start the app, and restore the client route.
4. Make sure the client URL returns the application response.

<!-- ndx-ste-mode: description -->
## Resource Cop Startup Admission (`startup_lease` v1)

On Linux, Sleepi can coordinate cold starts with [Resource Cop](Resource-Cop) (`startup_lease` v1).
Admission is off by default.

- **Admission only:** Resource Cop decides whether RAM, disk, and I/O headroom allow a start.
- **Consumer ownership:** Sleepi owns lifecycle, readiness, and shutdown.
- **No provider shutdown:** Resource pressure or a lost lease never authorizes stopping a running service.
- **Fail-closed:** When `admission` is present in `config.json`, a missing or invalid provider blocks new starts.
- **Readiness bounds:** Set `ready.absent_probe`, idempotent `start` scripts, and `ready.deadline_seconds` (`1`–`55` s).
- **Queue wait and cancel:** `sleepi status` shows the retry reason and delay. `sleepi cancel <SERVICE>` cancels a pending wait without stopping a started service.
