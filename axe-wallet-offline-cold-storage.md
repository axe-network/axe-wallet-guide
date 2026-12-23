![Axe Wallet offline cold storage guide](assets/axe-wallet-guide-article-banner.png)

# How to Use Axe Wallet Offline for Cold Storage

Keep keys on an offline computer and sign transactions away from the network.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Install the current build from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> on the offline computer.

Install Axe Wallet on a clean computer that never goes online, create the wallet there, and keep the seed phrase separate. You can generate addresses, review balances, export backups, sign messages, and sign raw transactions offline. Sending and swap features need a connection.

<!-- ARTICLE-BODY-BEGIN -->

## Set up a clean offline computer

Use a computer that you can keep disconnected from the internet. Install the current release from a verified file, then disconnect the network before you create the wallet. Do not install browser extensions, chat apps, or remote support tools on this machine. The fewer programs that can read the screen, the better.

A fresh install from a known release gives you a consistent wallet version. Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page to get the files and check the SHA-256 value on another machine before you copy the verified installer to the offline computer.

## Create the cold wallet and protect the seed

Create the wallet on the offline computer and write the 12-word BIP39 seed phrase by hand. Keep the paper away from the computer and never take a photo of it. If someone gets the phrase, they can move the coins on any device, even if your computer is encrypted.

Encrypt the wallet file with a passphrase that you keep separate from the seed phrase. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md">Axe Wallet seed phrase safety rules</a> explain how to store the paper and what to do if you shared the words.

The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-password-encryption.md">Axe Wallet password encryption guide</a> shows the menu path for the wallet file.

## Sign a transaction while offline

To send AXE from cold storage, create a new receiving address on the offline wallet and record it. Build the transaction with the wallet on the offline machine, review the address and amount on screen, and sign it with the wallet password. The app can sign messages and sign raw transactions without a network connection.

Check every character of the destination address before you sign. A transfer on the AXE network is irreversible once it confirms, so a wrong address cannot be undone by the project. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md">Axe Wallet desktop features guide</a> lists the offline tools and the status bar checks.

## Move the signed data back online

Copy the signed transaction to a clean USB drive that you use only for this purpose. Take the drive to an online computer with a synced wallet and broadcast the transaction there. Do not connect the offline computer to the internet just to send the transaction. Keep the USB drive clean and scan it on the online machine before you open files from it.

After broadcast, check the transaction on the network and wait for confirmations. Keep the offline machine disconnected and return the USB drive to safe storage. Sending funds, PrivateSend mixing, and atomic swaps cannot run while the wallet is offline.

## Review balances and backups on schedule

Open the offline wallet now and then to check the balance and the receiving addresses. Compare the balance with the public chain only from a second device; do not type the seed phrase into an explorer or website. Export a fresh `wallet.dat` backup after any change and keep it with the paper seed in a secure place.

The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is also where you check for updates. Update the offline computer from a verified file, never from a link in a message.

## FAQ

### Can I send AXE directly from an offline wallet?

No. The offline wallet signs the transaction, and an online machine broadcasts it. That separation is the point of cold storage.

### Does PrivateSend work offline?

No. PrivateSend mixing needs a connection to masternodes. Use an online wallet for mixing or keep the cold wallet for holding and signing.

### Can I view the balance without internet?

Yes. The offline wallet shows the last known balance and address list from its local wallet data. To confirm new incoming transactions, sync the chain data from a verified copy.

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

- [review Axe Wallet desktop features](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md)
- [keep your Axe seed phrase safe](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md)
- [encrypt Axe Wallet with a password](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-password-encryption.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
