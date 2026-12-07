# 05 – Homepage

Dashboard linking to every lab service. `http://192.168.0.252:3000`

## Deployment

- Defined in [docker-compose.yml](../docker/docker-compose.yml).
- Config files: `~/homelab/homepage/config/` (YAML; changes apply on page refresh).
- `HOMEPAGE_ALLOWED_HOSTS` set to the address `192.168.0.252:3000` (required to avoid a host validation error).
- Docker socket mounted at `/var/run/docker.sock:ro` for the container status/resource widgets.

## Layout

![Homepage dashboard](images/homepage-dashboard.png)

| Group      | Service          | Link                          | Status / Widget              |
| ---------- | ---------------- | ----------------------------- | ---------------------------- |
| Home       | Proxmox          | `https://192.168.0.253:8006`  | Yes                          |
| Home       | Pi-hole          | `http://192.168.0.252/admin/` | Yes                          |
| Home       | Jellyfin         | `http://192.168.0.252:8096`   | Yes                          |
| Games      | Minecraft Server | `192.168.0.252:25565`         | Yes (resource usage monitor) |
| Monitoring | Uptime Kuma      | `http://192.168.0.252:3001`   | Yes (service monitoring)     |

## Widget credentials

Currently, widgets do not use credentials; data comes from the Docker socket, site/ping checks, and Uptime Kuma's public status page (`homelab`).

When API widgets are added (Pi-hole, Jellyfin, Proxmox):
- Keys go in `.env` as `HOMEPAGE_VAR_*` and are referenced in `services.yaml` as `{{HOMEPAGE_VAR_NAME}}`, never written into the YAML.
- Proxmox gets a dedicated API token with the read-only **PVEAuditor** role, not root credentials.

## Security Notes

### Known risk: Docker socket access

The compose file mounts the Docker socket with `:ro`, but **`:ro` does not make the Docker API read-only.** It only prevents the socket file itself from being replaced. Anything that can talk to the socket can send any Docker API request: start containers, mount the host filesystem, run privileged containers. Access to the Docker socket is effectively **root on the VM**. Uptime Kuma deliberately does **not** mount the socket for this reason (see [06 – Uptime Kuma](06-uptime-kuma.md)).

| Item             | Detail                                                                                                                                                                                                                           |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Risk             | If Homepage were compromised, an attacker could take over the Docker VM                                                                                                                                                          |
| Likelihood       | Low: Homepage is LAN-only, not exposed through playit.gg                                                                                                                                                                         |
| Accepted because | Home lab, trusted LAN, convenience of container widgets                                                                                                                                                                          |
| Future fix       | Put **docker-socket-proxy** (e.g. `tecnativa/docker-socket-proxy`) between Homepage and the socket, allowing only read endpoints (`CONTAINERS=1`, everything else denied), and point Homepage at the proxy instead of the socket |

