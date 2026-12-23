![Axe Wallet Linux install guide](assets/axe-wallet-guide-article-banner.png)

# How to Install Axe Wallet on Linux

Extract the Linux archive and start the wallet without a package manager.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Download the current Linux archive from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you start.

Extract the zip archive, find the `axe-qt` launch file, and set it executable. Start the app from the extracted folder. When the window opens, write the 12-word seed phrase before you receive any AXE.

<!-- ARTICLE-BODY-BEGIN -->

## Download and verify the Linux archive

Use the `.zip` file from the official release page and compare its SHA-256 value before you extract it. The archive holds the Axe Wallet binaries and the `axe-qt` launch file. Do not use a package from a third-party repository or a copy from a forum post. When a new version appears, return to the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page.

Linux x64 systems such as Ubuntu 20.04 or later are supported. You need a desktop session with standard libraries and at least 20 GB of free SSD space for the chain data. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md">Axe Wallet download guide</a> shows how the Linux archive fits with the Windows and macOS files.

## Extract the archive and start the wallet

Right-click the downloaded zip in your file manager and choose Extract Here. Open the extracted folder and find `axe-qt`. If the file manager does not show it as launchable, open a terminal in that folder and run `chmod +x axe-qt`, then start it from the terminal with `./axe-qt`. You do not need to install the app system-wide.

Start the wallet once while you are online so it can find peers and begin the sync. The status bar at the bottom shows the peer count, wallet lock state, and block progress. If the window does not appear, check that the extracted folder is complete and that you extracted the archive, not just opened it inside the archive viewer.

## Set the data folder and first-run options

Axe Wallet keeps its data in `~/.axecore` on Linux. The wallet creates that folder on first launch. Back up `wallet.dat` after you create the wallet, and keep the 12-word seed phrase on paper away from the computer. Do not store the phrase in a desktop note or a cloud sync folder.

If you want to move the data folder later, close Axe Wallet first. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-data-folder-uninstall.md">Axe Wallet data folder and uninstall guide</a> lists the safe removal steps for all systems. Keep a copy of `wallet.dat` before any cleanup.

## Plan the install for offline signing

The desktop app can generate addresses, show balances, export backups, sign messages, and sign raw transactions while offline. Sending transactions, PrivateSend mixing, and atomic swaps need an internet connection. For a cold wallet, install on a clean machine and keep the seed phrase off the online machine.

The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-offline-cold-storage.md">Axe Wallet offline cold storage guide</a> describes the full workflow and the limits of offline use. Encrypt the wallet file if the offline computer is shared with anyone else.

## FAQ

### Is there a Linux package for Ubuntu or Debian?

The release is a zip archive that contains the launch file. You extract it and run `axe-qt` from the folder, so you do not need a package manager.

### Why will the Linux file not start after extraction?

The launch file needs execute permission. Set it with `chmod +x axe-qt` in the extracted folder, then start it again.

### Where is the wallet data folder on Linux?

The default data folder is `~/.axecore`. It holds the wallet file and chain data for the app.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [check the Linux file in the download guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md)
- [use Axe Wallet offline for cold storage](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-offline-cold-storage.md)
- [find the Axe Wallet data folder and uninstall](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-data-folder-uninstall.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
