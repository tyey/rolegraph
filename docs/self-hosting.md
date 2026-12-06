# Running rolegraph at home

For whoever runs the server: compose, `ROLEGRAPH_BIND`, the `/backups` bind mount, the off-server copy through Nextcloud, the Docker SSH context, upgrades and Restore (ADR 0020). Filled in by the image and compose slice of the backlog. Decided but not built yet: see ADRs [0009](adr/0009-home-server-docker-runtime.md), [0010](adr/0010-backups-and-full-replace-restore.md) and [0011](adr/0011-demo-data-per-browser.md).

- **Run at home**: one Docker image on a server on your LAN, with no login, so keep it off the internet. Set `ROLEGRAPH_BIND` to the server's LAN address, then `docker compose pull && docker compose up -d` with the root `compose.yaml`. Bind-mount `/backups` to a disk other than the data volume, for example a folder that Nextcloud shows as External Storage.
- **Backups**: one is made automatically for each day with a change, and the last 14 of those are kept. "Back up now" Backups, and the ones made before upgrades and Restores, are kept forever. Restore replaces all data.
