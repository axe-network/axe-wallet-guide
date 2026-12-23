![Axe Wallet seed phrase backup guide](assets/axe-wallet-guide-article-banner.png)

# How to Back Up an Axe Wallet Seed Phrase

Write the 12 words by hand, store them offline, and test the restore.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Download the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you create a wallet.

Axe Wallet uses a 12-word BIP39 seed phrase. Write the words by hand in order and store the paper offline, away from the computer. Test the backup with a restore before you send AXE to the wallet, because the project cannot recover a lost seed phrase.

<!-- ARTICLE-BODY-BEGIN -->

## Write the 12 words before you receive AXE

Create the wallet in Axe Wallet and copy the 12 words exactly as the app shows them. Check the order twice and read each word from the paper back to the screen. Do not correct spelling by guesswork; if a word looks wrong, restart the backup process and write the new phrase.

Use a pen on paper or a metal backup plate. Do not take a screenshot, paste the phrase into a note app, or store it in a cloud document. A photo of the seed phrase can be copied by any app that reads your photo library, and a cloud note can sync to every device on the account.

## Store the backup away from the computer

Keep the paper in a locked drawer or a safe that is not next to the computer. A second copy in another trusted location protects against fire or loss, but each copy raises the risk of someone finding it. Choose the number of copies based on your own risk and never send the phrase to yourself in a message.

Do not tell anyone the words, including someone who claims to be support. The project and its community will never ask for a seed phrase, a private key, or a wallet password. If a person or page asks for the words, stop and treat it as a theft attempt. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md">Axe Wallet seed phrase safety rules</a> list the common tricks.

## Test the backup with a restore

Before you put real funds in the wallet, restore the seed in a second wallet on the same device or on a clean device. Check that the restored wallet shows the same receiving addresses as the original. Then delete the test wallet if you do not need it, because the seed can open both wallets.

A restore test proves the paper copy is complete and readable. Follow <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-restore-seed-phrase.md">restore Axe Wallet from a seed phrase</a> for both restore paths: the wallet file and the 12-word phrase. Keep the original wallet open while you compare addresses.

## Encrypt the wallet file after the backup

After the paper seed is secure, add a passphrase in Settings > Encrypt Wallet. The encryption protects the wallet file if someone copies it from your disk. A forgotten passphrase cannot be recovered, so the paper seed phrase is still the final recovery path.

Use a long passphrase that you do not use on any other service. Store it separately from the seed phrase, because one stolen place should not give an attacker both. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-password-encryption.md">Axe Wallet password encryption steps</a> cover the menu path and a safe passphrase change.

## Manage the wallet file backup

The wallet file `wallet.dat` in the data folder is a second way to restore the wallet. Copy it only to encrypted storage and keep the copy offline. If the file is lost, the 12-word seed phrase still restores the wallet. If both are lost, the coins are unreachable.

Check the backup after every major change: a new wallet, a passphrase change, or a move to a new computer. Do not rely on an old screenshot or a file with an unclear date. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> link is the source for the app you use to restore.

## FAQ

### What is a seed phrase?

A seed phrase is a list of 12 words that can recreate the keys for an Axe Wallet. Anyone who has the words can control the coins, so keep them offline and private.

### Should I store the seed phrase in a password manager?

No. A password manager can be useful for passwords, but the seed phrase should stay on paper or metal away from the internet. Use a separate, offline copy.

### How many copies of the seed phrase should I make?

At least one secure copy is required, and a second copy in a separate trusted location protects against fire or loss. Keep every copy private and check them on a schedule.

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

- [restore Axe Wallet from a seed phrase](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-restore-seed-phrase.md)
- [keep your Axe seed phrase safe](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md)
- [encrypt Axe Wallet with a password](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-password-encryption.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
