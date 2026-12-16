# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Infrastructure-as-notes for a single home server (`docker.horck.net`, 192.168.10.15, Ubuntu Server on an N100 mini PC). There is no build, lint, or test suite. The repo holds Docker Compose stacks, host config files, and markdown READMEs that are step-by-step install runbooks. Upstream: `github.com/jhorck/docker`.

## Where files live and where commands run

- On the server the repo is cloned at **`/opt/docker`**. All paths in the READMEs and compose files (`/opt/docker/...`) refer to that location.
- The working copy you are probably editing (`/mnt/docker`) is an **NFSv4-over-TLS mount of the server's `/opt/docker`** (`root_squash`), mounted on a workstation (192.168.10.142). Edits here go straight to the live server files. Root-owned and 9001-owned paths can't be written from the client.
- The workstation also has a local `docker`. Running `docker compose` here talks to the **workstation's** Docker daemon, not the server's. Stack commands (`docker compose up -d`, `docker logs`, `nginx -t`, `systemctl reload nginx`) have to run on the server.
- Files under `etc/` and `usr/` are copies or templates of host files. They are installed by hand on the server (`cp`, symlink, or `install`) as each README describes. Editing them in the repo does **not** change the running system. One exception: `/etc/nginx/sites-available` on the server is a symlink to `/opt/docker/etc/nginx/sites-available`.

## Architecture

Each top-level directory (`dockge/`, `mosquitto/`, `openhab/`) is a separate Compose stack with its own `compose.yaml`, `README.md` (setup runbook), and `.gitignore` for runtime data and secrets. Dockge manages all of them through `DOCKGE_STACKS_DIR=/opt/docker`, so new stacks belong in a new top-level directory with a `compose.yaml`.

Traffic and TLS flow:
- **nginx on the host** terminates TLS for web UIs. It proxies `openhab.horck.net` → `127.0.0.1:8080` and `dockge.horck.net` → `127.0.0.1:5001`. A new web service needs a site file in `etc/nginx/sites-available/`, a symlink in `sites-enabled`, and DNS entries on the router (OpenWrt `uci` dnsmasq domains for IPv4 and the IPv6 ULA address `fd38:9ee0:7a3b:10::15`).
- **One wildcard certificate** for `horck.net` lives in `/etc/ssl/horck.net/`. nginx uses it, and the Mosquitto container mounts it read-only. The private key is group `1883` (the mosquitto UID) with mode 640, and the directory is `root:1883` 750. Keep these permissions when changing anything cert-related.
- **Cert renewal**: the router runs acme.sh and `scp`s the cert to `certsync@server:~/incoming/`. Then `usr/local/sbin/install-horck-certificates` (run via a narrow sudoers rule) validates the cert/key pair, installs it atomically, reloads nginx, and sends `SIGHUP` to the `mosquitto` container. Any new service that uses the cert must be reloaded from that script.
- **Mosquitto** binds directly to 192.168.10.15 on ports 1883 (plain) and 8883 (TLS). Anonymous access is off, and logins come from `config/passwordfile` (gitignored, owned by 1883).
- **openHAB** runs with `network_mode: host` (for UPnP/mDNS discovery, pinned to `enp1s0` through `EXTRA_JAVA_OPTS`) as UID/GID 9001. It connects to Mosquitto over TLS at `mqtt.horck.net:8883`.
- **Homer** (dashboard on the router, origins `https://homer.horck.net` and `https://192.168.10.1`) has an openHAB smart card that needs admin-only endpoints. Homer's `config.yml` is public, so it holds no token. Instead, the openHAB nginx site allows CORS only for those origins, and for exactly `GET /rest/systeminfo` and `GET /rest/things?summary=true` it adds an admin API token. That token lives in `/etc/nginx/secrets/openhab-homer.conf` (root 600, not in git, `set $homer_openhab_auth "Bearer ..."`). `nginx -t` fails if that file is missing. Never widen the match to full `/rest/things`: that response includes thing config such as the Hue key and MQTT login. openHAB's own CORS is turned off (`org.openhab.cors:enable=false`); just commenting the line out doesn't turn it off.

## openHAB config conventions (`openhab/conf/`)

- Text-based config (`things/`, `items/`, `rules/`, `sitemaps/`, `transform/`, `services/*.cfg`) is mounted into the container at `/openhab/conf`. openHAB hot-reloads it. `userdata/` is runtime state and is gitignored.
- Secrets are kept out of config files: `openhab/.env` (gitignored) defines `MQTT_USERNAME`, `MQTT_PASSWORD` and `HUE_APPLICATION_KEY`. Compose passes them into the container, and `.things` files reference them as `"${ENV:MQTT_USERNAME}"`. Use the same pattern for new credentials; a new variable needs `docker compose up -d` to recreate the container.
- The mounted directories (`conf/`, `userdata/`, `addons/`) must stay owned by `9001:9001` or the container can't read or write them.
- Hue things are generated from the Karaf console (`openhab:hue hue:bridge-api2:1 things`), as the comment at the top of `things/hue.things` says.

## README style

The READMEs are the user's personal runbooks: short headings followed by ```` ```console ```` blocks of copy-pasteable commands. Optional or debug commands are commented out with `#`, and labels like "On router:" / "On docker server:" / "On client:" say where each block runs. Match this style when documenting new steps.
