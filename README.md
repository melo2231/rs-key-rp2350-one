<!-- SPDX-License-Identifier: AGPL-3.0-only -->

# RS-Key for Waveshare RP2350-One

[Русская версия](README.ru.md)

Turn a Waveshare RP2350-One into a USB security key for FIDO2 and WebAuthn
passkeys. RS-Key also supports hardware-backed SSH keys, OpenPGP, PIV and
OATH TOTP/HOTP through compatible host tools.

This repository is based on [RS-Key at `fe475aff`](https://github.com/TheMaxMur/RS-Key/commit/fe475aff71a77141b03620d7f2d36c32b5105a82).
The bundled `board-waveshare-one` UF2 was built by upstream GitHub Actions at
that commit. The current source tree includes newer Rust dependencies.
Windows detected the board as `RS-Key Security Key` after flashing this image.
The same UF2 can be flashed from Linux.

## Build the RP2350-One firmware

Open the latest successful **RP2350-One firmware** run in [GitHub Actions](https://github.com/melo2231/rs-key-rp2350-one/actions/workflows/build-rp2350-one.yml).
Download the artifact for that commit. It contains `rs-key-waveshare-one.uf2`
and `SHA256SUMS`. The build links both TrustZone firmware stages and checks the
resulting UF2 before uploading it.

To build locally in the Linux Nix development shell, run:

```sh
nix develop -c env BOARD=waveshare-one bash scripts/build.sh
```

The output is `target/trustzone/combined.uf2`. The board workflow runs on
pushes and pull requests to `main`. The upstream CI, Pages deployment and
research workflows are available separately for manual use.

## Flash the board

If your board already stores credentials, keep a backup or another sign-in
method before upgrading. On first boot the firmware automatically migrates
readable legacy storage to v2. A migrated board requires v2-aware firmware.

1. Hold **BOOT** while plugging the board into a USB port. Release it when the
   disk named `RP2350` appears.
2. Copy [`rs-key-waveshare-one-ci-fe475aff.uf2`](release-images/rs-key-waveshare-one-ci-fe475aff.uf2)
   onto that disk. The board restarts and the disk disappears.
3. Register a test passkey at [WebAuthn.io](https://webauthn.io/). Choose a USB
   security key in the browser or system dialog, set the key PIN if prompted,
   and briefly press **BOOT** when asked to touch the key. Test signing in with
   the same account name.

The current UF2 came from the [upstream CI run](https://github.com/TheMaxMur/RS-Key/actions/runs/45074979952).
Its SHA-256 is `ef2721064464139dab5f4b205aedaff38c2c376232695fffa6095e5d913f3227`.
The [v0.4.11 release image](release-images/rs-key-v0.4.11-default.uf2), its
[checksum list](release-images/SHA256SUMS) and
[Sigstore bundle](release-images/SHA256SUMS.sigstore.json) are historical files.

## Manage the key with PicoForge

PicoForge is a desktop app that talks to the key over USB. Plug in the board
normally, then open **Home → Refresh**. **Configuration** has device settings
such as LED brightness. **Passkeys** handles the FIDO2 PIN and discoverable
passkeys stored on the key. [PicoForge documentation](https://docs.librekeys.org/picoforge/picoforge/index.html)

- **Windows:** download the appropriate `-setup.exe`. If **FIDO2 Information**
  is missing on **Home**, reopen PicoForge using **Run as administrator** and
  refresh again. [Windows setup](https://github.com/librekeys/picoforge/wiki/Installation#windows)
- **Linux:** download the AppImage for your CPU, make it executable and run it
  from your desktop session. [PicoForge downloads](https://github.com/librekeys/picoforge/releases/latest)

## Check and manage the key on Linux

Run these as your regular user after the board has restarted. On Debian or
Ubuntu, the tools are in the `usbutils` and `fido2-tools` packages.

```sh
lsusb -d 1209:f1d2
fido2-token -L
```

The first command checks that USB sees this release. The second should list the
FIDO device. If it is visible over USB but your desktop user lacks access to the
FIDO device, install the included udev rule from the repository root, then
unplug and reconnect the board.

```sh
sudo install -m 0644 setup/linux/70-rs-key.rules /etc/udev/rules.d/
sudo udevadm control --reload
```

OpenPGP, PIV and OATH use the separate PC/SC interface. For these features,
check that `pcscd` is running and that `pcsc_scan` lists the reader. Some CCID
driver builds need an entry for `1209:F1D2`. [Linux PC/SC setup](docs/linux.md)

RS-Key also includes command-line tools. Run `nix develop` from the repository
root, then use these commands. The Python CLI can also be installed without
Nix. [CLI setup](tools/README.md)

```sh
rsk status
rsk identify
rsk led --transport fido --get
rsk fido list-passkeys
rsk-tui
```

## Passkey source shown by websites

PicoForge can change the USB product name. A website chooses its own passkey
label, often using the FIDO2 model identifier (AAGUID), so changing the USB
name has no effect on that label. Some sites let you rename a passkey in your
account settings. [RS-Key AAGUID and metadata](docs/guides/aaguid-metadata.md)

## Source and license

The firmware is based on TheMaxMur/RS-Key commit
`fe475aff71a77141b03620d7f2d36c32b5105a82`. This package adds board setup
documentation, Linux udev rules, dependency updates and the original CI image.
[Upstream README](README.upstream.md)

RS-Key is distributed under [AGPL-3.0-only](LICENSE). See the original
[NOTICE](NOTICE) for attribution.
