![Axe Wallet setup guide hub](assets/axe-wallet-setup-guide-hub-banner.png)

# Axe Wallet Guide

Download, install, back up, restore and secure the Axe Wallet desktop app.

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


> Start from the official release page and keep the 12-word seed phrase offline.

## A complete setup library for Axe Wallet

The Axe Wallet Guide collects practical walkthroughs for the official desktop wallet on Windows, macOS and Linux. It covers the first download, the installer steps for each system, the settings that protect the wallet file, and the recovery path when a computer fails. Each guide starts with the result you want and then gives the exact menu path or command, so you can follow it on a clean machine without guessing.

The set includes 12 guides. Some help you install and update the app, some protect the seed phrase and wallet passphrase, and some fix common problems such as a stalled sync or a missing data folder. Every guide uses the same release files and the same 12-word BIP39 seed phrase. Use the release page for downloads and hashes, and use these guides for the steps around the app.

## Wallet guides grouped by task

### Download and install the desktop app

Use the [Axe Wallet download guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md) to pick the Windows setup file, the macOS disk image or the Linux archive and check the SHA-256 value before you open it.

Follow the [Axe Wallet Windows install steps](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-windows.md) to run the setup program, handle the SmartScreen prompt and finish the first launch.

Follow the [Axe Wallet macOS install guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-macos.md) to mount the disk image, move the app to Applications and approve the first launch.

Follow the [Axe Wallet Linux install guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-linux.md) to extract the archive, mark the `axe-qt` launch file executable and start the wallet.

### Learn the settings and status bar

Read the [Axe Wallet desktop features guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md) for the wallet encryption, Coin Control, Tor and SOCKS5 settings and the peer and sync indicators in the status bar.

### Back up and restore the wallet

Follow the [Axe Wallet seed phrase backup guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md) to write the 12 words in order, store the paper safely and test the copy before you need it.

Use the [Axe Wallet seed phrase restore guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-restore-seed-phrase.md) to rebuild the wallet from the 12 words or a `wallet.dat` file on a clean computer.

### Secure, update and clean up the wallet

Read the [Axe Wallet password encryption guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-password-encryption.md) to add or change the passphrase that locks the wallet file on your computer.

Follow the [Axe Wallet update guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-update-release.md) to check the installed version, compare it with the current release and update without losing wallet data.

Use the [Axe Wallet offline cold storage guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-offline-cold-storage.md) to keep a wallet on an offline computer and move signed transactions to an online machine.

Read the [Axe Wallet data folder and uninstall guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-data-folder-uninstall.md) to find `wallet.dat`, back it up and remove the app and data safely.

Fix a wallet that stops at a block with the [Axe Wallet sync troubleshooting guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md) and its peer, build and data folder checks.

## Wallet problems and first fixes

A wallet that shows the wrong balance or stops at one block needs a sync check first. Download the [current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest), then follow the [sync troubleshooting steps](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md) to compare peers and the data folder.

If the app will not open after an update, keep the `wallet.dat` file before you reinstall. The [data folder guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-data-folder-uninstall.md) shows the exact path on each system and the safe order for a fresh install.

A forgotten passphrase blocks the wallet file, and the project cannot reset it. Restore from the paper seed phrase with the [restore guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-restore-seed-phrase.md) and write a new passphrase after the restore.

## Wallet setup questions

### Which file do I need for my system?

Pick the Windows setup file for Windows, the disk image for macOS and the zip archive for Linux. The [download guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md) lists the file names and the SHA-256 check for each one.

### Can I move my wallet to another computer?

Yes. Restore the 12-word seed phrase or copy `wallet.dat` into the data folder on the new machine. The [restore guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-restore-seed-phrase.md) shows both paths and the address check.

### Does an update erase my wallet?

No. An update keeps the wallet data folder and the keys. Still, write the seed phrase on paper and make a backup before you install the [current release](https://github.com/axe-network/axe-core-wallet/releases/latest).

### Why does the first sync take so long?

A fresh wallet can need one to three hours on an SSD with broadband to catch up with the chain. The [sync guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md) shows how to check progress and peers while it runs.

## How to install Axe Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe">axe-core-wallet-v1.7.0.1-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `f54c4d124c80f6998144c1d751d7baff97900a78972e4af050397919474efc28`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg">axe-core-wallet-v1.7.0.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `983079d63f51fd793bca01723e58a1b9ff30e64d7c945b910a8158ea582e9c7f`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip && unzip -o app.zip && chmod +x axe-qt && ./axe-qt
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip">axe-core-wallet-v1.7.0.1-linux.zip</a>.
2. Extract the archive.
3. Run `axe-qt`.

Check the download: run the command below and compare the result with `e87a1265b9360574890b5dc864301c6904af1dae1ba8bc3ea1f5e6ae7fce7172`.

```bash
sha256sum app.zip
```


## About this guide hub and license

The Axe Wallet Guide is the setup hub for the official Axe Wallet desktop app. The guides link to the owner release page for every download and keep all wallet work inside the desktop app. This repository is released under the MIT licence, and the main app source is available under the same licence in [axe-core-wallet](https://github.com/axe-network/axe-core-wallet).
