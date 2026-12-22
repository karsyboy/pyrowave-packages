# Pyrowave pacman repository

A signed pacman repository, `[pyrowave]`, for Arch Linux, CachyOS and other
Arch-based x86_64 systems. It provides:

| Package | Contents |
| --- | --- |
| `pyroshine-bin` | [Pyroshine](https://github.com/karsyboy/pyroshine) streaming host: server, systemd service, udev rules, PyroWave library, web management interface and desktop tray (from 0.18 it replaces `pyroshine-ui-bin`) |
| `nightjar-bin` | [Nightjar](https://github.com/RamazanKara/nightjar) streaming client with PyroWave decoding, built by the [karsyboy/nightjar](https://github.com/karsyboy/nightjar) fork; it replaces the archived `pyrolight-bin` |
| `pyroshine-prerelease-bin` | `pyroshine-bin` on the prerelease channel |

Each package repackages the Arch package attached to the project's GitHub
release. The `-bin` packages follow stable releases; the `-prerelease-bin`
packages follow the newest release including prereleases (tags
`vX.Y.Z-prerelease` or `vX.Y.Z-prerelease.N`), so they move on to the stable
release that follows. Each new release is published here as soon as the
project's release workflow finishes.

## Setup

Trust the repository's signing key, then add the repository to pacman:

```sh
curl -fsSL https://raw.githubusercontent.com/karsyboy/pyrowave-packages/main/keys/pyrowave.asc | sudo pacman-key --add -
sudo pacman-key --lsign-key A8054CC188EAE0293E3EA5B509DC88C65239130E
printf '\n[pyrowave]\nServer = https://github.com/karsyboy/pyrowave-packages/releases/download/x86_64\n' | sudo tee -a /etc/pacman.conf
```

The key fingerprint is `A8054CC188EAE0293E3EA5B509DC88C65239130E`
(*Pyrowave pacman repository (karsyboy)*).

## Install and upgrade

```sh
# Streaming host (web interface and desktop tray included)
sudo pacman -Syu pyroshine-bin
sudo systemctl enable --now "pyroshine@$USER"

# Streaming client
sudo pacman -Syu nightjar-bin
```

### Prerelease builds

To test prereleases, install the `-prerelease-bin` package instead; pacman
offers to remove the stable package it replaces:

```sh
sudo pacman -Syu pyroshine-prerelease-bin
```

Prerelease versions drop the `-` from the tag (`0.18.0prerelease.1` for
`v0.18.0-prerelease.1`), so pacman orders them before the release (`0.18.0`).
To go back to stable releases, install `pyroshine-bin` again; while the prerelease is newer than the newest stable release, that
installs an older version.

The five prerelease versions before the newest one stay downloadable. To roll
back to one, install it by its version; the next `sudo pacman -Syu` moves on to
the newest again:

```sh
sudo pacman -U https://github.com/karsyboy/pyrowave-packages/releases/download/x86_64/pyroshine-prerelease-bin-0.26.0prerelease.7-1-x86_64.pkg.tar.zst
```

`sudo pacman -Syu` upgrades them with the rest of the system. After a Pyroshine
upgrade, restart the service: `sudo systemctl restart "pyroshine@$USER"`.

`nightjar-bin` replaces the archived `pyrolight-bin` and `pyrolight-prerelease-bin`
on the next `sudo pacman -Syu`. Nightjar keeps its own settings and client
identity, so pair it with each host once.

To remove the repository, uninstall its packages, delete the `[pyrowave]`
section from `/etc/pacman.conf`, and run
`sudo pacman-key --delete A8054CC188EAE0293E3EA5B509DC88C65239130E`.

## How it works

The [Publish workflow](.github/workflows/publish.yml) runs when Pyroshine's
release workflow starts it after publishing a release, every six hours
(which picks up Nightjar releases of the fork), when started by hand, and on
pushes that change a package. It runs
[scripts/sync.sh](scripts/sync.sh) in an Arch container, which:

1. Finds each package's newest release: stable releases (tags `vX.Y.Z`) for
   the `-bin` packages, stable releases and prereleases (tags
   `vX.Y.Z-prerelease[.N]`) for the `-prerelease-bin` packages. It updates
   `pkgver` (and `_tag` for prerelease packages), checksums and `.SRCINFO` with
   [scripts/update-pkgbuild.sh](scripts/update-pkgbuild.sh). A PKGBUILD prepared
   for a release that is not out yet (its `pkgver` is newer, checksums `SKIP`)
   waits for it.
2. Builds and signs every package file the database does not list yet.
3. Adds them to the signed `pyrowave` database and uploads packages, then the
   database, to the `x86_64` release of this repository.
4. Removes packages whose directory is gone from the database (retired
   packages), then deletes package files the database no longer lists, except
   the last five versions of the `-prerelease-bin` packages.

The workflow then commits the updated PKGBUILDs. A published package file is
never replaced, because pacman caches packages by file name.

## Maintenance

| Task | How |
| --- | --- |
| Publish by hand | Run the **Publish** workflow from the Actions tab |
| Fix a PKGBUILD | Edit it, bump `pkgrel`, run `makepkg --printsrcinfo > .SRCINFO` and push; make the same fix in the project's other channel |
| Change dependencies | Keep `depends` of both Pyroshine channels in sync with the `archlinux` overrides in Pyroshine's `nfpm.yaml`, and `nightjar-bin`'s with the Nightjar `.deb`'s Depends and Recommends |
| Retire a package | Delete its directory; the next Publish removes it from the database and deletes its files |
| Test locally | `GPGKEY=<fingerprint> STORE=/tmp/pyrowave-repo scripts/sync.sh` publishes to a directory instead of GitHub |

Secrets:

| Repository | Secret | Value |
| --- | --- | --- |
| `pyrowave-packages` | `PACMAN_SIGNING_KEY` | ASCII-armored private key for the fingerprint above, without a passphrase |
| `pyroshine` | `PACKAGES_DISPATCH_TOKEN` | Fine-grained token with access to `pyrowave-packages` only and the **Actions: Read and write** permission, so their release workflows can start **Publish** |

If a release's **Update pacman repository** job fails (for example, an expired
token), run **Publish** by hand after fixing it; it catches up on every
unpublished release.
