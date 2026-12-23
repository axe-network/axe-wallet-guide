![Axe Wallet password encryption guide](assets/axe-wallet-guide-article-banner.png)

# How to Encrypt Axe Wallet with a Password

Add a passphrase to the wallet file and keep the seed phrase separate.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Update to the current build from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you change wallet security settings.

Open Settings > Encrypt Wallet in Axe Wallet and set a passphrase for the wallet file. The wallet uses AES-256-CBC encryption. A forgotten passphrase cannot be recovered, so keep the 12-word seed phrase safe before you encrypt the wallet.

<!-- ARTICLE-BODY-BEGIN -->

## Open the wallet encryption setting

Start Axe Wallet and wait for the main window to load. Open Settings and choose Encrypt Wallet. The dialog asks for a new passphrase and a confirmation. Use a passphrase that you can type without a lookup, and keep it separate from the 12-word seed phrase.

Encryption protects the wallet file on disk if someone copies it from your computer. It does not hide your balance or transaction history on the network. Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> link when you want to check the current security settings in a new build.

## Choose a passphrase you can remember

Use a long passphrase that you do not use on any other website or app. A mix of words with a number or symbol is fine, but length matters more than fiddly rules. Do not reuse a pin code or a password from an email account. Do not store the passphrase in the same place as the seed phrase.

If you use a password manager, store the passphrase there and keep the seed phrase on paper or metal. One stolen place should not give an attacker both. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-seed-phrase-backup.md">Axe Wallet seed phrase backup guide</a> explains how to store the paper copy before you set the password.

## Change or remove the passphrase safely

After encryption, the same settings area lets you change the passphrase. Enter the current passphrase first, then choose the new one. If you think the passphrase was exposed, change it on a clean computer and move funds to a new wallet when the old seed may also be exposed.

Axe Wallet does not offer a recovery path for a forgotten passphrase. If you forget it and still have the seed phrase, restore the wallet from the 12 words and create a new passphrase. Fill the paper backup first, because a restore replaces the wallet file. If the seed phrase is also lost, the coins are unreachable.

## Keep the seed phrase separate from the password

The password protects the wallet file. The seed phrase controls the wallet itself. An attacker who finds the paper phrase can restore the wallet anywhere, even if your computer is encrypted. Keep the paper in a locked place that is not next to the computer and never type the phrase into a web page or chat.

The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md">Axe Wallet seed phrase safety rules</a> list the common tricks and what to do if you shared the words. Do not send a seed phrase to support, a moderator, or a person who offers to recover funds. The project cannot undo a transfer or recover coins from a stolen phrase.

## Review the other security settings

The desktop app also offers an encrypted wallet backup, manual Coin Control, and Tor or SOCKS5 proxy settings. Coin Control lets you choose exact UTXOs when you move funds or manage masternode collateral. The proxy settings let you send wallet traffic through your own Tor or SOCKS5 service.

The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md">Axe Wallet desktop features guide</a> explains each control and the status bar padlock. Use the padlock to confirm the wallet is locked when you leave the computer. A locked wallet still shows the balance but asks for the passphrase before it sends a transaction.

## FAQ

### Can I recover a forgotten wallet passphrase?

No. The passphrase cannot be recovered. Restore the wallet from your 12-word seed phrase and set a new passphrase.

### Does encryption hide my transactions from other people?

No. It protects the wallet file on your computer. Network transactions remain visible on the public ledger unless you use PrivateSend or your own network privacy tool.

### Should I encrypt the wallet before or after the seed backup?

Write and test the seed phrase backup first. Then encrypt the wallet file so a forgotten passphrase never locks you out of the funds.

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
- [keep your Axe seed phrase safe](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md)
- [review Axe Wallet desktop features](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
