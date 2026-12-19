# Quadlets

Services and self-hosted applications as plain [Podman Quadlets](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html). They need Podman 6+ and systemd, and have no placeholders: install them as they are. On NixOS they should work as well, as best effort: see [Pods' NixOS setup](https://github.com/foxws/pods/blob/main/docs/installation.md#nixos-best-effort).

Every directory is one application, with a `pods.yml` that describes it: its label, description, author, icon, category, website, source repository and notes. [Pods](https://github.com/foxws/pods) lists these in its catalog. A service has two sources:

- `development/` publishes its port on `127.0.0.1` and needs no secrets, like a local development stack.
- `production/` keeps it on its own network and reads passwords and keys from Podman secrets.

| Application | Sources | Development port |
| ----------- | ------- | ---------------- |
| postgres | production, development | 5432 |
| mariadb | production, development | 3306 |
| mysql | production, development | 3307 |
| redis | production, development | 6379 |
| valkey | production, development | 6380 |
| memcached | production, development | 11211 |
| meilisearch | production, development | 7700 |
| typesense | production, development | 8108 |
| rustfs | production, development | 9000, console 9001 |
| mailpit | development | SMTP 1025, inbox 8025 |
| jellyfin, immich, nextcloud, vaultwarden, memos, syncthing, adguardhome, homarr, glance, glances, whoami, whoami-pod, qbittorrent, sabnzbd, sablier | the directory itself | see their `pods.yml` |

The homelab applications come from [francoism90/dotfiles](https://github.com/francoism90/dotfiles). Some bind a directory of your home folder, such as `~/Media` for Jellyfin, through a `.volume` with `Type=none`. Make sure the directory exists, or point the volume somewhere else with a drop-in (see below).

## Installing

With Pods, pick an application from the catalog on the Install application page. Pods creates the secrets it needs.

By hand, create the secrets the `.container` files name, then install the directory:

```bash
printf '%s' "$(openssl rand -base64 24)" | podman secret create postgres-password -
podman quadlet install --application=postgres postgres/production/
systemctl --user start postgres.service
```

## Changing an installed application

Don't edit the installed units: a reinstall or update replaces them. Put your changes in a drop-in next to them instead, in `~/.config/containers/systemd/<application>/<unit>.d/*.conf`, which Quadlet merges into the unit:

```ini
# ~/.config/containers/systemd/jellyfin/jellyfin-media.volume.d/path.conf
[Volume]
Device=/var/mnt/media
```

```ini
# ~/.config/containers/systemd/jellyfin/jellyfin.container.d/port.conf
[Container]
# An empty value clears the PublishPort= of the unit, the next adds yours.
PublishPort=
PublishPort=127.0.0.1:18096:8096
```

Then run `systemctl --user daemon-reload` and restart the application. A key that takes one value, such as `Device=` or `Image=`, is replaced. A key that can repeat, such as `Environment=`, `Volume=` or `PublishPort=`, is added to, unless you clear it first with an empty value. lpod writes its own drop-ins there too, such as for on-demand applications and the Pods proxy.

## Connecting from an application

Join the service's network and use its name as the host:

```ini
[Container]
Network=systemd-postgres
# DB_HOST=postgres, DB_PORT=5432
```

## pods.yml

Every application describes itself in a `pods.yml`, like the one below. To learn more about it, such as setup steps, volumes, routes for the proxy and suspend, see [Application manifest (pods.yml)](https://foxws.nl/pods/manifest) in the Pods documentation.

```yaml
version: 1
name: mariadb
label: MariaDB
description: Relational database compatible with MySQL
author: foxws
icon: i-lucide-database        # a Lucide icon
category: Databases
website: https://mariadb.org
repository: https://github.com/MariaDB/server
notes: Shown before installing.

sources:                       # paths are relative to this directory
  production:
    path: production
  development:
    path: development

secrets:
  mariadb-root-password:
    description: Password of the MariaDB root user
    generate: true
```

## Contributing

Contributions are welcome: a new application, a fix, or a better default. Open a pull request with the application's directory, its `pods.yml` and a row in the table above. [AGENTS.md](AGENTS.md) lists the conventions the units follow, and CI checks every `pods.yml` and runs Quadlet's dry run on every directory.

## Your own catalog

You can also keep applications of your own. Fork this repository, or start one with the same layout: a directory per application, with a `pods.yml` next to its units. Then add it in Pods under **Settings**, **Catalog**, next to foxws/quadlets or in its place. Pods lists the applications of every repository there, and a private one works over SSH. See [Catalog](https://foxws.nl/pods/manifest#catalog) in the Pods documentation.
