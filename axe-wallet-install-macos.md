![Axe Wallet macOS install guide](assets/axe-wallet-guide-article-banner.png)

# How to Install Axe Wallet on macOS

Mount the disk image, copy the app, and approve the first open.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Download the current macOS disk image from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you start.

Open the disk image and drag the app to Applications. On the first launch, right-click the app and choose Open, then confirm. When the wallet window opens, create the backup seed phrase before you receive any AXE.

<!-- ARTICLE-BODY-BEGIN -->

## Open the macOS disk image

Get the `.dmg` file from the official release page and compare its SHA-256 value with the published value. Double-click the disk image to mount it. A Finder window shows the Axe Wallet icon next to an Applications shortcut. If the disk image does not open, download it again from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page.

macOS 12 or later is the supported system. Apple silicon and Intel Macs both run the desktop app. Keep the disk image open until the app copy finishes, then eject it from Finder.

## Copy the app to Applications

Drag the app icon onto the Applications folder shortcut in the disk image window. This copies the app into Applications so macOS can find it from Launchpad. Do not run the app directly from the mounted disk image, because updates and permissions behave better from Applications.

If you want to check the file list before you download, the <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md">Axe Wallet download guide</a> explains the three platform files. The macOS disk image is the only file you need for a Mac.

## Approve the first launch

Double-click the app in Applications. If macOS says the app cannot be opened because it is from an unidentified developer, close the dialog, right-click the app, choose Open, and confirm the open action. This is the standard macOS check for a project build without a paid Apple signature.

After the first open, start the app normally from Launchpad. The sync progress bar at the bottom shows peer count, lock state, and block progress. Check Help > About Axe Core for the installed version.

## Create the wallet and record the seed phrase

Axe Wallet shows a 12-word BIP39 seed phrase when it creates the wallet. Write the words by hand in the correct order and store the paper away from the Mac. Do not type the phrase into a web page, a message, or a notes app. The seed phrase is the only way to restore the wallet if the disk fails.

The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md">Axe Wallet seed phrase backup guide</a> lists the storage rules and a restore test. Keep the wallet file in `~/Library/Application Support/AxeCore` and include a backup of `wallet.dat` in your normal disk backup after the paper seed is safe.

## Add a wallet password after the first open

Open Settings and choose Encrypt Wallet to set a passphrase for the wallet file. Use a long phrase you can remember and keep the seed phrase separate. A forgotten passphrase cannot be recovered, so the paper seed phrase remains the final way to regain access.

The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-password-encryption.md">Axe Wallet password encryption guide</a> covers the menu path and what to do before you change the passphrase. Do not reuse a password from another app.

## FAQ

### Do I need to allow the app in Privacy and Security settings?

The right-click Open step is enough on most Macs. If macOS still blocks the app, open System Settings > Privacy and Security and use Open Anyway after you confirm the hash.

### Where does the wallet keep its data on macOS?

The data folder is `~/Library/Application Support/AxeCore`. Back up `wallet.dat` before you reset the Mac or remove the app.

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

- [check Axe Wallet files for all systems](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md)
- [back up an Axe Wallet seed phrase](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md)
- [encrypt Axe Wallet with a password](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-password-encryption.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
