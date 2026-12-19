# tailscale-derp COPR Build Repository

This repository automates building packages of [derper](https://github.com/tailscale/tailscale/tree/main/cmd/derper), Tailscale's DERP relay server, for Fedora COPR, always from the latest stable [tailscale/tailscale](https://github.com/tailscale/tailscale) release.

Tailscale's own package repository ships only `tailscale` and `tailscaled`; upstream says of derper "You must build and update the `cmd/derper` binary yourself. There are no packages."

## Features

- **Stable releases only**: Tracks the newest `vX.Y.Z` tag with an even minor version, which is how Tailscale marks stable releases
- **Pinned builds**: `versions.json` records the version and the commit its tag points at; the build fails if upstream moves the tag
- **Current Go toolchain**: Tailscale's `go.mod` usually needs a newer Go than Fedora ships, so the build downloads the toolchain `go.mod` names, verified against `sum.golang.org`
- **Version stamps**: `derper -version` reports `x.y.z-t<commit>`, the same form `build_dist.sh` produces
- **Unprivileged service**: `derper.service` runs as a systemd dynamic user with only `CAP_NET_BIND_SERVICE`
- **COPR integration**: Fully automated builds via `.copr/Makefile`

## How It Works

1. A scheduled GitHub Action runs `check_versions.sh --update` every 6 hours
2. When a new stable tag appears, the script updates `versions.json`, commits and pushes
3. The Action then asks COPR to build through the project's webhook
4. The COPR Makefile clones the pinned tag, checks it against the pinned commit and makes the source tarball
5. It generates the spec from `.copr/tailscale-derp.spec.in` and builds the SRPM
6. COPR builds the RPMs; `%build` fetches the Go toolchain and modules

## COPR Setup

1. Create a new COPR project named `tailscale-derp` at https://copr.fedorainfracloud.org/
2. Enable "Internet access during builds" in project settings (the Go toolchain and modules are downloaded in `%build`)
3. Add a package `tailscale-derp` with source type "Custom (SCM method)"
4. Set the SCM URL to this GitHub repository
5. Set the build method to "make srpm"
6. Copy the project's custom webhook URL (Settings, Integrations) into the GitHub secret `COPR_WEBHOOK_URL`

## Installation

```bash
sudo dnf copr enable reversejames/tailscale-derp
sudo dnf install tailscale-derp
```

Set `DERPER_HOSTNAME` (and any other flags in `DERPER_FLAGS`) in `/etc/sysconfig/derper`, then:

```bash
sudo systemctl enable --now derper
```

The service refuses to start while `DERPER_HOSTNAME` is empty: derper's built-in default is `derp.tailscale.com`.

Open TCP 80 and 443 and UDP 3478, or the ports you set with `-a`, `-http-port` and `-stun-port`.

### Files

- `/usr/bin/derper` - the server
- `/etc/sysconfig/derper` - hostname and flags
- `/var/lib/derper/derper.key` - node private key, created on first start
- `/var/lib/derper/certs/` - LetsEncrypt certificates, or your own for `-certmode manual`

With `DynamicUser=yes` systemd keeps the state in `/var/lib/private/derper`; `/var/lib/derper` is a symlink to it.

### --verify-clients

`-verify-clients` needs `tailscaled` running on the same host, and upstream says the two "must be built from the same git revision". Install `tailscale` from [Tailscale's repository](https://pkgs.tailscale.com/stable/), not Fedora's, so both packages follow the same releases.

## Upgrades

The package restarts `derper.service` on every upgrade. That drops every connection it relays until clients reconnect or fail over to another DERP region. If several DERP hosts update automatically, stagger their update timers so they don't restart together.

## Local Testing

To test the build locally:

```bash
cd .copr
make srpm outdir=.
rpmbuild --rebuild tailscale-derp-*.src.rpm
```

`make srpm` builds the version in `versions.json`; pass `VERSION=` and `COMMIT=` to build another. `rpmbuild` needs `golang`, `systemd-rpm-macros` and internet access.

To check for a new release without changing anything:

```bash
./check_versions.sh --check-only
```

## Requirements

The SRPM build needs:
- `git`
- `curl`
- `rpm-build`
- Internet access to github.com and download.copr.fedorainfracloud.org

The RPM build needs:
- `golang` 1.21 or newer (only to download the toolchain `go.mod` names)
- Internet access to proxy.golang.org and sum.golang.org

## License

The build scripts are provided as-is. Tailscale, including derper, is licensed under BSD-3-Clause.
