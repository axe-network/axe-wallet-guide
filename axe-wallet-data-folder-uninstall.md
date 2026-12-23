![Axe Wallet data folder and uninstall guide](assets/axe-wallet-guide-article-banner.png)

# Axe Wallet Data Folder and Safe Uninstall

Find the data folder, back up the wallet, and remove the app safely.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Download the current build from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you back up or reinstall the app.

Axe Wallet stores its data in `%APPDATA%\AxeCore` on Windows, `~/Library/Application Support/AxeCore` on macOS, and `~/.axecore` on Linux. Back up `wallet.dat` and confirm the 12-word seed phrase before you delete the app or the data folder.

<!-- ARTICLE-BODY-BEGIN -->

## Find the Axe Wallet data folder on each system

The data folder holds the wallet file, chain data, and configuration. On Windows, open the Run box and enter `%APPDATA%\AxeCore`. On macOS, open Finder, choose Go to Folder, and enter `~/Library/Application Support/AxeCore`. On Linux, the path is `~/.axecore` in your home directory.

Close Axe Wallet before you open the folder or copy files. If the app is running, the wallet file can be locked or only partly written. The current release uses the same folder names; the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source if you need to reinstall after cleanup.

## Back up the wallet before you remove anything

Copy `wallet.dat` to an encrypted offline drive and confirm the 12-word seed phrase on paper. Do not rely on a chain data copy alone. If the seed phrase is lost, the project cannot recover the coins and nobody can reverse a transfer. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md">Axe Wallet seed phrase backup guide</a> lists the storage rules.

Write down the folder path and the app version before you change anything. If the app will not start, you can still copy `wallet.dat` from the folder. Restore that file later by placing it back in the same path before launch.

## Uninstall the app without losing access

On Windows, open Settings > Apps and remove Axe Wallet. The uninstall removes the program but can leave the data folder in `%APPDATA%\AxeCore`. On macOS, drag the app from Applications to the Trash, then empty the Trash. On Linux, delete the extracted app folder; the data folder `~/.axecore` stays in your home directory.

Removing the data folder is a separate decision. Delete it only after the wallet file backup is safe and the seed phrase is readable. If you want a clean start, rename the data folder instead of deleting it, open the app, and confirm the new folder works. You can delete the old folder later.

## Reinstall or retry sync after cleanup

Reinstall from the verified file on the release page. If you kept the data folder, the app should load the existing wallet and continue the sync. If you moved the chain data for a clean retry, the app downloads the chain again and the wallet balance appears after sync.

The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-windows.md">Axe Wallet Windows install steps</a> show the setup order for a fresh install.

If the wallet stops at one block after reinstall, the <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md">Axe Wallet sync troubleshooting guide</a> explains how to check peers, the build, and the data folder without touching the seed phrase.

## Keep the right files when you move computers

Move `wallet.dat` and the paper seed phrase, not the whole old system. A new computer needs the current app and the wallet file or seed. Do not copy browser profiles, old installers, or unknown wallet files. Install from the release page after the seed backup is safe.

If you sold or gave away the old computer, remove the data folder so the wallet file does not stay on the disk. Confirm the seed phrase is readable on the new computer first. A wallet created from the seed on a clean device gives the same addresses and balance after sync.

## FAQ

### Does uninstalling Axe Wallet delete my coins?

No. The coins stay on the AXE network. Uninstalling the app can remove the program, while the wallet file and seed phrase still restore access.

### Can I delete the data folder if I have the seed phrase?

Yes, once the seed phrase is readable and tested. You can restore the wallet from the 12 words on a clean install. Keep a backup of `wallet.dat` anyway.

### Where is `wallet.dat` stored on Linux?

It is in `~/.axecore`. Open the folder from your home directory and copy the file while Axe Wallet is closed.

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

- [back up the Axe Wallet seed phrase](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md)
- [install Axe Wallet on Windows](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-windows.md)
- [fix Axe Wallet sync problems](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
