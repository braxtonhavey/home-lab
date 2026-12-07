# 06 – Uptime Kuma

Self-hosted monitoring that alerts me when a service goes down, ideally before my family notices.

`http://192.168.0.252:3001` (LAN only)

## Deployment

- Defined in [docker-compose.yml](../docker/docker-compose.yml).
- Image: `louislam/uptime-kuma:2` (pinned to version 2, so a future version can't install itself)
- Data in `~/homelab/uptime-kuma`
- Database: `SQLite`
- [x] Admin account created

```yaml
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    dns:
      - 1.1.1.1
      - 8.8.8.8
    ports:
      - "3001:3001"
    volumes:
      - ./uptime-kuma:/app/data
    environment:
      TZ: ${TZ}
```

## Monitors

| Name             | Type              | Target                                                                 | Group           | Tags        | Status |
| ---------------- | ----------------- | ---------------------------------------------------------------------- | --------------- | ----------- | ------ |
| Internet         | Ping              | `1.1.1.1`                                                              | Infrastructure  |             |        |
| Router           | Ping              | `192.168.0.254`                                                        | Infrastructure  |             |        |
| Proxmox          | HTTP(s)           | `https://192.168.0.253:8006` (ignore TLS errors)                       | Infrastructure  |             |        |
| Pi-hole DNS      | DNS               | Resolve `example.com` (A record) via resolver `192.168.0.252`, port 53 | Family Services | `docker-vm` |        |
| Pi-hole Admin    | HTTP(s)           | `http://192.168.0.252/admin/`                                          | Family Services | `docker-vm` |        |
| Jellyfin         | HTTP(s) - Keyword | `http://192.168.0.252:8096/health`, keyword `Healthy`                  | Family Services | `docker-vm` |        |
| Homepage         | HTTP(s)           | `http://192.168.0.252:3000`                                            | Family Services | `docker-vm` |        |
| Minecraft LAN    | TCP Port          | `192.168.0.252:25565`                                                  | Minecraft       | `docker-vm` |        |
| Minecraft Public | TCP Port          | playit.gg game tunnel address and port                                 | Minecraft       | `public`    |        |

**Groups:** `Infrastructure`, `Family Services`, `Minecraft` (created first as monitors of type **Group**).

**Tags:**

- `docker-vm`: services on 192.168.0.252. If all of them go red at once, the problem is the VM, not one service.
- `public`: the only check that goes through the internet (tests the playit.gg tunnel, which the LAN check can't see).

### Common settings

|Setting|Value|Why|
|---|---|---|
|Heartbeat Interval|60 s||
|Retries|2 (3 for Minecraft Public)|One missed check doesn't trigger an alert|
|Heartbeat Retry Interval|30 s|Confirms an outage faster|
|Resend Notification if Down X Times|0 (30 for Pi-hole DNS)|Alert once; Pi-hole DNS reminds every 30 min because it breaks the whole family's internet|
|Timeout|10 s (15 s for Minecraft Public)||
|Domain Name / Certificate Expiry Notification|Off|Monitoring IPs, self-signed or no certificates|
|Upside Down Mode|Off||
|IP Family|IPv4||
## Status Page

![Uptime Kuma status page](images/uptime-kuma-status-page.png)

- Slug: `homelab`, at `http://192.168.0.252:3001/status/homelab`
- Sections match the monitor groups: Infrastructure, Family Services, Minecraft
- Status pages don't require a login, so anyone on the LAN can view it. Nothing sensitive goes in monitor names or descriptions.
- [x] Status page created
- [x] Homepage widget added (`services.yaml`):


```yaml
- Uptime Kuma:
    icon: uptime-kuma.png
    href: http://192.168.0.252:3001
    description: Service monitoring
    widget:
      type: uptimekuma
      url: http://192.168.0.252:3001
      slug: homelab
```

## Notifications

- [x] Notification method chosen and tested
- [x] Set as **Default enabled** and applied to all existing monitors

## Settings and Security

- [x] Time zone set to America/Denver (Settings → General)
- [x] Monitor history retention set to 60 days (Settings → Monitor History) to keep the SQLite file small
- [x] Strong admin password
- [x] 2FA enabled (Settings → Security)

## Notes

> For now, Uptime Kuma runs on the same VM it monitors, so it can't alert if the whole VM or host is down. In the future, a second instance on separate hardware will be implemented.

> **SQLite is effectively permanent.** Uptime Kuma doesn't officially support migrating an existing SQLite database to MariaDB. Not a concern at this scale.

> **Keep the data folder on the VM's local disk.** When the NAS arrives, don't move `~/homelab/uptime-kuma` to an NFS share. SQLite can corrupt over network file systems. Only Jellyfin media goes on the NAS.

> **If Pi-hole DNS stays red** while Pi-hole is working, check that the monitor's Resolver Server is `192.168.0.252` and not the default `1.1.1.1`.