# ProxCenter Wiki

[ProxCenter](https://github.com/yjscloud/ProxCenter) is a self-hosted web management panel for
**Proxmox VE 8.x / 9.x**: full lifecycle for virtual machines and **LXC containers**, a cloud-init
template pipeline, networking and firewall, monitoring dashboards, snapshots and backups, an
in-browser VNC console, multi-user permissions and an audit log — plus SSH brute-force protection,
port and process anomaly detection, and security baseline hardening. Apache-2.0.

![Dashboard](https://github.com/yjscloud/ProxCenter/raw/main/docs/screenshots/dashboard.png)

> The repository [README](https://github.com/yjscloud/ProxCenter#readme) is the authoritative
> source for the full feature list and every configuration option. This wiki only expands on the
> three things people actually get stuck on — installing, configuring and troubleshooting. If
> something is broken, start with [Troubleshooting](EN-Troubleshooting).

**中文版请看 [首页](Home)。**

## Where to start

| I want to… | Read |
|---|---|
| install it in one command, then change the password | [Installation](EN-Installation) |
| create a token on PVE and grant permissions (**the step people trip over**) | [Token and permissions](EN-Token-and-Permissions) |
| look up what some `.env` variable does | [Configuration reference](EN-Configuration) |
| the panel will not open / lists are empty / PVE is unreachable | [Troubleshooting](EN-Troubleshooting) |
| reset a password for a user inside a VM or container | [Reset a guest password](EN-Reset-Guest-Password) |

## Three-minute version

**Step 1 — create a token on a PVE node and grant it permissions** (do not use `root@pam`):

```bash
pveum user add panel@pve --comment "ProxCenter panel"
pveum user token add panel@pve panel --privsep 0
pveum acl modify / --user panel@pve --roles PVEVMAdmin,PVEDatastoreUser,PVESDNUser,PVEAuditor,PVEVMUser
```

The command prints a `full-tokenid` (like `panel@pve!panel`) and a token secret. You will paste
both into the panel later.

**Step 2 — install it on the machine that will run the panel.** Docker is the shortest path:

```bash
curl -fsSLO https://raw.githubusercontent.com/yjscloud/ProxCenter/main/docker-compose.yml
docker compose up -d
```

Sign in at `http://<your-ip>:8080` as `admin` with `ProxCenter@2026`, then change that password.
Prefer bare metal with `sudo ./deploy.sh`? See [Installation](EN-Installation) — it generates random
credentials and prints the initial admin password exactly once.

**Step 3 — after signing in, do two things**:

1. top-right user menu → **Profile** → change the password;
2. **Settings → Proxmox connection** → fill in host / Token ID / Token Secret.

## Links

- Repository and full documentation: <https://github.com/yjscloud/ProxCenter>
- English README: <https://github.com/yjscloud/ProxCenter/blob/main/README.en.md>
- Issues and suggestions: <https://github.com/yjscloud/ProxCenter/issues>
- Releases: <https://github.com/yjscloud/ProxCenter/releases>
