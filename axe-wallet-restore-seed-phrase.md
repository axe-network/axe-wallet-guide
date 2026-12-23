![Axe Wallet seed restore guide](assets/axe-wallet-guide-article-banner.png)

# How to Restore Axe Wallet from a Seed Phrase

Restore from the 12-word phrase or the wallet file on a clean device.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Install the current build from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you start a restore.

Use the 12-word BIP39 phrase or a backed-up `wallet.dat` to restore the wallet. Restore only inside the Axe Wallet app on your own device. Never type the phrase into a website, a chat, or a support form.

<!-- ARTICLE-BODY-BEGIN -->

## Choose the restore path that matches your backup

Axe Wallet supports two restore paths. The 12-word seed phrase recreates the wallet keys from the words. A backed-up `wallet.dat` restores the wallet file itself. Use the seed phrase when the wallet file is lost or damaged, and use the wallet file when you copied it cleanly from the same app.

If you have both, prefer the seed phrase test on a clean device first. It proves the words are complete before you need them in an emergency. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md">Axe Wallet seed phrase backup guide</a> explains how to write and store the words.

## Restore from the 12-word seed phrase

Close any wallet that already uses the same seed. Start Axe Wallet with the restore flag and the 12 words in order:

```text
-usehd=1 -mnemonic="word1 word2 word3 word4 word5 word6 word7 word8 word9 word10 word11 word12"
```

Only run this command on a computer you control, with the wallet app from the official release. Do not paste the phrase into a web page or a remote terminal. After the app starts, confirm the receiving addresses match the original wallet before you receive funds.

If you do not use the command line, restore the wallet through the app restore screen when it appears on first launch. The result is the same: the app asks for the 12 words in order and rebuilds the wallet from them. Do not change the word order to make a phrase fit.

## Restore from a wallet.dat file

Close Axe Wallet completely. Copy your backed-up `wallet.dat` into the data folder before you launch the app. The data folder paths are `%APPDATA%\AxeCore` on Windows, `~/Library/Application Support/AxeCore` on macOS, and `~/.axecore` on Linux. Start the app and wait for the wallet to load.

If you keep the original wallet file, move it aside instead of overwriting it. That way you can return to the original file if the backup is the wrong copy. Do not import a `wallet.dat` from an unknown source, because it can contain a different wallet.

## Check the restored balance after sync

The restored wallet shows the expected balance only after the chain sync catches up. A fresh sync can take about 1 to 3 hours on an SSD with a broadband connection. Keep the app open and connected while the status bar shows block progress.

If the app will not start, <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> and install it from the official page before you retry the restore.

If the balance is missing after sync, check that you restored the correct seed and that the wallet is on the right network. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md">Axe Wallet sync troubleshooting guide</a> covers peer and data folder checks. Do not send a test payment until the restored receiving address matches your record.

## Use a clean device for cold storage

For a cold wallet, restore on a clean offline computer that never visits the internet. Keep the seed phrase off that computer, and sign transactions offline. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-offline-cold-storage.md">Axe Wallet offline cold storage steps</a> show how to move signed transactions to an online machine.

After the restore, create a fresh seed if you suspect the old phrase was exposed. Move remaining funds to the new wallet from a clean device. The project cannot recover funds from a stolen seed or reverse a transaction.

## FAQ

### Can I restore a wallet on a phone?

Axe Wallet is a desktop app for Windows, macOS and Linux. There is no mobile app, so a restore happens on a desktop computer.

### Does the restore need the same computer?

No. The seed phrase restores the wallet on any clean computer with the Axe Wallet app. The wallet file copy is tied to the file, not the computer.

### What if one word of the seed phrase is missing?

A 12-word phrase needs all 12 words in the correct order. Check your paper backup and any metal copy. Do not guess words or ask anyone online for a missing word.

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

- [back up an Axe Wallet seed phrase](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md)
- [use Axe Wallet offline for cold storage](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-offline-cold-storage.md)
- [fix Axe Wallet sync problems](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-sync-not-working.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
