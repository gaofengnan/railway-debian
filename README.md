![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/gaofengnan/railway-debian/total)
![GitHub Downloads (all assets, latest release)](https://img.shields.io/github/downloads/gaofengnan/railway-debian/latest/total)
![GitHub Release](https://img.shields.io/github/v/release/gaofengnan/railway-debian)
![GitHub Release Date](https://img.shields.io/github/release-date/gaofengnan/railway-debian)

<h1>
   <p align="center">
     <a href="https://www.debian.org/"><img src="https://github.com/gaofengnan/railway-debian/blob/main/debian-logo.png" alt="Debian Logo" width="104"></a>
     <a href="https://railway.com/"><img src="https://github.com/gaofengnan/railway-debian/blob/main/railway-logo.svg" alt="Railway Logo" width="104"></a>
     <br>Railway CLI for Debian
   </p>
</h1>
<p align="center">
 Deploy and manage your Railway projects from the terminal.
</p>

# Railway CLI for Debian

> Fork of [dariogriffo/railway-debian](https://github.com/dariogriffo/railway-debian) (MIT); the original packaging is by Dario Griffo. Served at [deb.gaofn.xyz](https://deb.gaofn.xyz) for Debian 12 (bookworm) and 13 (trixie).

This repository contains build scripts to produce the _unofficial_ Debian and
Ubuntu packages (.deb) for the [Railway CLI](https://github.com/railwayapp/cli/)
hosted at [deb.gaofn.xyz](https://deb.gaofn.xyz)

**The package is `railwayapp`; the command is `railway`.** `railwayapp` is the
name of upstream's own `.deb` (and of its crate), so an install of upstream's
`.deb` is taken over by apt: upstream's `<version>-1` sorts just above ours
for the same version, and below ours from the next upstream release on. Neither Debian nor Ubuntu ship the
Railway CLI (`railway-gtk` in the archives is an unrelated train-timetable
app, and installs `/usr/bin/railway-gtk`, not `/usr/bin/railway`).

Currently supported distros are:
- Debian Bookworm (v12), Trixie (v13), Forky (v14), Sid
- Ubuntu Jammy (22.04), Noble (24.04), Questing (25.10), Resolute (26.04), Stonking (26.10)

Supported architectures (every Linux build upstream publishes):
- amd64 (x86_64), arm64 (aarch64), armhf (32-bit ARM, hard float), i386 (32-bit x86)

Every one is upstream's static musl binary, with no dependencies, so it runs
on every suite. Which architectures each suite actually carries is up to the
distribution (e.g. Ubuntu has no i386 packages on the mirror). Upstream
publishes no armel, ppc64el, riscv64 or s390x builds.

One package per architecture is built and shared by every suite
(`railwayapp_<version>-<build>~griffo_<arch>.deb`). It ships upstream's
binary unchanged as `/usr/bin/railway`, the same path as upstream's `.deb`.

### Updates and `railway upgrade`

The CLI decides how it was installed from where its binary lives. In
`/usr/bin` it counts as a system package: it never downloads or swaps in a
new release itself, `railway upgrade` only prints upgrade instructions, and
`railway autoupdate status` reports "Notification only". Updates come through
apt (`sudo apt update && sudo apt upgrade`).

This is an unofficial community project to provide a package that's easy to
install on Debian. If you're looking for the Railway CLI source code, see
[railwayapp/cli](https://github.com/railwayapp/cli/).

## Install/Update

### The Debian way

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://deb.gaofn.xyz/deb.gaofn.xyz.gpg -o /etc/apt/keyrings/deb.gaofn.xyz.gpg
sudo curl -fsSL https://deb.gaofn.xyz/deb.gaofn.xyz.sources -o /etc/apt/sources.list.d/deb.gaofn.xyz.sources
# Debian 12 (bookworm): fetch deb.gaofn.xyz-bookworm.sources instead
sudo apt update
sudo apt install -y railwayapp
```

Then log in and deploy:

```sh
railway login
railway up
```

### Manual Installation

1. Download the .deb package for your architecture from
   the [Releases](https://github.com/gaofengnan/railway-debian/releases) page.
2. Install it with apt.

```sh
sudo apt install ./<filename>.deb
```
## Updating

To update to a new version, just follow any of the installation methods above. There's no need to uninstall the old version; it will be updated correctly.

## Building

### Build for single architecture
```sh
./build.sh <railway_version> <build_version> <architecture>
# Example: ./build.sh 5.91.2 1 arm64
```

### Build for all architectures
```sh
./build.sh <railway_version> <build_version> all
# Example: ./build.sh 5.91.2 1 all
```

## Roadmap

- [x] Produce a .deb package on GitHub Releases
- [x] Set up a debian mirror for easier updates
- [x] Multi-architecture support (amd64, arm64, armhf, i386)

## Disclaimer

- This repo is not open for issues related to the Railway CLI. This repo is only for _unofficial_ Debian packaging.
