---
layout: default
title: Installation with Podman
nav_order: 2
description: "A step by step tutorial on how to use Podman to deploy Offen."
permalink: /running-offen/tutorials/configuring-deploying-offen-podman/
parent: For operators
---

<!--
Copyright 2020 - Offen Authors <hioffen@posteo.de>
SPDX-License-Identifier: Apache-2.0
-->

# Installation with Podman

Configuring and deploying Offen Fair Web Analytics using Podman
{: .no_toc }

This tutorial walks you through deploying a standalone, single-node Offen Fair Web Analytics instance with Podman and a SQLite database file. It follows the same steps as the [Docker tutorial][docker-tutorial] and uses Podman's Docker-compatible CLI.

[gh-issues]: https://github.com/offen/offen/issues
[email]: mailto:hioffen@posteo.de
[docker-tutorial]: ../configuring-deploying-offen-docker/

---

## Prerequisites

Podman needs to be installed, and the machine needs DNS records for `offen.example.com` (or the domain you are using) pointing to it. Ports 80 and 443 must be reachable from the public internet. See the [documentation for subdomains][domain-doc] for details.

[domain-doc]: ../../setting-up-using-subdomains/

Rootless Podman cannot bind ports below 1024 by default. Either allow unprivileged low ports on the host:

```
sudo sysctl net.ipv4.ip_unprivileged_port_start=80
```

or run the commands below with `sudo podman` if you prefer a rootful container.

## Storing your data

Create volumes for the SQLite database and the SSL certificates, and create a runtime configuration file:

```
podman volume create offen_data
podman volume create offen_certs
mkdir -p ~/.config
touch ~/.config/offen.env
```

If you are using rootless Podman, keep the config file owned by your user and make sure the container user can write to the volumes. The image runs as UID `10000` and GID `10001`, so for a rootful setup use `sudo chown 10000:10001 ~/.config/offen.env`.

## Running the `setup` command

```
podman run -it --rm \
  -v offen_data:/var/opt/offen \
  -v offen_certs:/var/www/.cache \
  -v ~/.config/offen.env:/etc/offen/offen.env \
  offen/offen:{{ site.offen_version }} setup \
  -email me@mysite.com \
  -name mysite \
  -populate
```

## Running Offen

Start the container in the background. Podman's `--network host` option is the simplest way to expose ports 80 and 443 without extra port mappings:

```
podman run -d --name offen --network host \
  -v offen_data:/var/opt/offen \
  -v offen_certs:/var/www/.cache \
  -v ~/.config/offen.env:/etc/offen/offen.env \
  offen/offen:{{ site.offen_version }}
```

Check that it is running and view its logs:

```
podman ps
podman logs -f offen
```

Podman does not restart containers automatically unless you create a systemd unit or pass `--restart=always` with a container manager. To keep Offen running across reboots, generate a systemd unit for the rootless user:

```
podman generate systemd --new --name offen > ~/.config/systemd/user/offen.service
systemctl --user daemon-reload
systemctl --user enable --now offen.service
loginctl enable-linger "$USER"
```

The remaining steps — configuring the subdomain, updating the instance and checking the logs — are the same as in the [Docker tutorial][docker-tutorial].

[issues]: https://github.com/offen/offen/issues
