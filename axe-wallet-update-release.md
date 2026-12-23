![Axe Wallet update guide](assets/axe-wallet-guide-article-banner.png)

# How to Update Axe Wallet to the Current Release

Check your version, back up, install over the old app, and keep the data.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Open the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> and compare your version with the current release.

Open Help > About Axe Core and compare the version with the release page. Back up the seed phrase and wallet file, then install the current build over the old app. The data folder stays in place, so the updated wallet keeps the same keys and chain data.

<!-- ARTICLE-BODY-BEGIN -->

## Check which Axe Wallet version you run

Open Axe Wallet and check Help > About Axe Core on Windows or Linux, or Axe Core > About Axe Core on macOS. Tools > Information also shows the client version. Write the version down and compare it with the release page. If the release page shows a newer tag, plan the update.

The release page lists the file for each system and its SHA-256 value. Read the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> entry before you download anything. A version shown in a search result or a chat message is not a release note.

## Back up before you replace the app

Close Axe Wallet and confirm that the 12-word seed phrase is readable. If you have not tested the seed with a restore, do that first. Also copy `wallet.dat` from the data folder to an encrypted offline drive. A backup turns a failed update into a short restore instead of a lost wallet.

The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md">Axe Wallet seed phrase backup guide</a> lists the paper storage rules. Do not update while the wallet is syncing or while a transaction is pending. Wait for the wallet to settle, then close it cleanly.

## Install the new release over the old version

Download the current file for your system and compare its SHA-256 value with the release page. Run the Windows setup file, open the macOS disk image and replace the app, or extract the Linux archive and replace the old launch folder. You do not need to uninstall the old app first on Windows or macOS.

The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md">Axe Wallet download guide</a> explains which file belongs to each platform. Keep the old installer until the new app opens and shows the expected version. If the file name and hash do not match, stop and download again.

## Confirm the update and keep the data folder

Open the updated app and check Help > About Axe Core again. The version should match the release page. The status bar should show peer activity and block progress, and the wallet should show the same balance after sync. The data folder remains `%APPDATA%\AxeCore` on Windows, `~/Library/Application Support/AxeCore` on macOS, and `~/.axecore` on Linux.

Do not delete the data folder as part of an update. If the app cannot read the old folder, move it aside instead of deleting it. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-data-folder-uninstall.md">Axe Wallet data folder and uninstall guide</a> shows how to keep `wallet.dat` safe while you repair the install.

## Update after a dynamic network change

When the network changes protocol rules, an old client can stop at the last block it understands. The current release includes the network changes and the same wallet format. After you install it, the client continues from the stored chain data and asks for no new seed phrase.

If the updated app still stops at one block, check for peer activity and free disk space. Restart the app once, then give the sync time to catch up. Do not install a client from an unknown source to speed up the update.

## FAQ

### Do I need to uninstall the old Axe Wallet first?

No. Install the current release over the old version and keep the data folder in place. Uninstalling first adds work and can put the wallet file at risk.

### Will an update ask for my seed phrase?

No. An update replaces the app files and reads the existing wallet from the data folder. It should not ask for the seed phrase.

### Can I update while the wallet is syncing?

Close the wallet first and let the app stop cleanly. A clean stop protects the chain data and the wallet file during the update.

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

- [choose the right Axe Wallet download](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md)
- [find the data folder and uninstall safely](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-data-folder-uninstall.md)
- [back up the Axe Wallet seed phrase](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
