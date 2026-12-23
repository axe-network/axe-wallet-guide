![Axe Wallet Windows install guide](assets/axe-wallet-guide-article-banner.png)

# How to Install Axe Wallet on Windows

Run the Windows setup file and complete the first launch safely.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Download the current Windows setup file from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you start.

Open the Windows setup file and finish the setup steps. If SmartScreen shows a warning, choose More info and then Run anyway after you check the SHA-256 value. When the wallet opens, write down the 12-word seed phrase before you receive any AXE.

<!-- ARTICLE-BODY-BEGIN -->

## Start from the verified Windows setup file

Use the Windows setup file from the official release page, not a file from a chat, a video description, or a search advert. The release page lists the file name and its SHA-256 value. Compare both before you double-click the file, then follow the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page when a new version appears.

Windows 10 (1909) or later 64-bit is the supported system. Keep the installer in your Downloads folder and leave the browser open on the release page until the app opens. If you are unsure which file belongs to Windows, read the download guide before you continue.

## Handle the SmartScreen prompt

If Windows Defender SmartScreen shows the message Windows protected your PC, choose More info and then Run anyway. This message appears because the project release is not signed with a paid Windows certificate, not because the file is damaged. Check the SHA-256 value first so the warning does not make you skip the proof.

Do not turn off real-time protection for the whole system. If the file is blocked by another security tool, restore it from quarantine only after the hash matches the release page. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md">Axe Wallet download guide</a> shows how to compare files across all three systems.

## Complete the setup and open Axe Wallet

The setup program asks for a destination folder and then finishes the install. Start Axe Wallet from the Start menu or from the desktop shortcut the installer creates. The first window shows the main wallet area and a status bar at the bottom with peer count, lock state, and sync progress.

Wait for the app to open before you change network or disk settings. If the window does not appear, start it again from the Start menu and check the status bar for activity. Record the version from Help > About Axe Core so you know which release is installed.

## Write the seed phrase before you receive funds

When Axe Wallet creates a wallet, it shows a 12-word BIP39 seed phrase. Write the words by hand in order and store the paper offline. Do not save the phrase in a screenshot, a note app, or a cloud drive. The phrase restores the wallet on a new device and can move every coin in it.

Follow <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md">back up the Axe Wallet seed phrase</a> for the full storage checklist. You can also encrypt the wallet file with a passphrase after the paper backup is secure.

## Use the same release path for updates

Later updates come from the same release page. Check Help > About Axe Core, compare it with the release page, and download the new Windows setup file if the version is newer. Keep your seed phrase backup current before any update, and follow <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-update-release.md">the Axe Wallet update steps</a> so the data folder stays under the app.

The wallet keeps its data in `%APPDATA%\AxeCore` on Windows. Do not move or delete that folder unless you have a backup of `wallet.dat` and the seed phrase. A clean update replaces the program files and leaves the wallet data in place.

## FAQ

### Do I need to remove an older Axe Wallet version first?

No. Run the current Windows setup file and let it update the installed app. Keep the data folder in place so your wallet and blockchain data remain available.

### Where is the wallet data on Windows?

The data folder is `%APPDATA%\AxeCore`. It holds the wallet file and chain data. Back up `wallet.dat` before you repair or remove the app.

### The app opens with no peer count. What should I do?

Check your internet connection and wait for the sync to begin. The status bar shows peer activity and block progress; a fresh start can take a short time before peers respond.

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

- [download Axe Wallet for every system](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md)
- [back up the Axe Wallet seed phrase](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md)
- [update Axe Wallet to the current release](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-update-release.md)
- [download the latest Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
