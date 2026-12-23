![Axe Wallet desktop features guide](assets/axe-wallet-guide-article-banner.png)

# Axe Wallet Desktop Features and Security Settings

What the self-custodial Axe Wallet app does and where each control lives.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Get the current app from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you review the features.

Axe Wallet is a self-custodial desktop wallet for the AXE network on Windows, macOS and Linux. It holds your keys on your device, shows sync and peer status, and includes wallet encryption, Coin Control, PrivateSend, masternode tools, and a built-in swap. The same app lets you sign transactions offline for cold storage.

<!-- ARTICLE-BODY-BEGIN -->

## What the desktop wallet does on your device

Axe Wallet keeps the keys on the computer where you installed it. The project does not hold your coins and cannot reverse a transfer. The main window shows balances, transaction history, receiving addresses, and a status bar with peer count, wallet lock state, and block sync progress. The wallet works on Windows, macOS, and Linux from the same release page.

A fresh wallet starts with a 12-word BIP39 seed phrase. Write the phrase by hand before you receive AXE, because the project cannot recover a lost seed. The app can export a backup of `wallet.dat` and can restore from the seed or the wallet file later.

## Security controls in Settings

Open Settings to reach the security controls. Encrypt Wallet adds optional AES-256-CBC encryption with a passphrase you choose. You can change the passphrase later, but a forgotten passphrase cannot be recovered. Keep the seed phrase separate from the encrypted file and do not reuse a password from another service.

The app also offers encrypted wallet backup, manual Coin Control for choosing exact UTXOs, and Tor or SOCKS5 proxy settings. The status bar padlock shows whether the wallet is locked. Use Coin Control when you need to select a specific UTXO, for example when you manage masternode collateral or move a single labeled amount.

## Swap and PrivateSend inside the wallet

The built-in swap is a peer-to-peer atomic swap for AXE against BTC or USDT. It is non-custodial and uses an on-chain HTLC contract, so the wallet never holds your funds during the trade. The confirmation screen shows the locked quote, estimated network fees, the guaranteed minimum received, and a pending tracker. Learn the full flow in <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md">how the Axe Wallet built-in swap works</a> before you try a large trade.

PrivateSend is an opt-in mixing feature that uses masternodes and fixed denominations of 0.001, 0.01, 0.1, 1, and 10 AXE. Standard transactions stay transparent on the public ledger, and PrivateSend does not hide your IP address without Tor or a VPN. The <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-privatesend.md">PrivateSend in Axe Wallet guide</a> explains the limits and the settings.

## Masternode tools in the same app

Open Settings > Options > Wallet and enable Show Masternodes Tab. The new Masternodes tab shows My Masternodes with collateral status, PoSe score, payout address, and last paid block, plus All Masternodes for the network list. Operators can also use `axe-cli` commands from the same release.

The tab is a status view, not a shortcut around the setup steps. Read <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md">how to check Axe Wallet masternode status</a> so you know what ENABLED, PRE_ENABLED, and POSE_BANNED mean. Keep the collateral wallet on the current release before you change any node setting.

## Offline signing and cold storage

The wallet can generate addresses, show balances, export backups, sign messages, and sign raw transactions while the computer is offline. Sending transactions, PrivateSend mixing, and swaps need an internet connection. For cold storage, install on a clean device, keep the seed phrase off that device, and move only signed transactions to the online machine.

The desktop app is only one part of the setup. The paper seed backup and the encryption passphrase protect different risks, so use both. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> link stays the source for updates and security fixes.

## FAQ

### Does Axe Wallet hold my coins for me?

No. It is a self-custodial wallet. Your keys stay on your device, and only you can sign a transfer.

### Can I use the wallet without an internet connection?

Yes, for address generation, balance review, backups, message signing, and raw transaction signing. Sending and swap features need a connection.

### Where do I see the wallet version?

Open Help > About Axe Core on Windows or Linux, or Axe Core > About Axe Core on macOS. Tools > Information also shows the client version.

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

- [how the Axe Wallet built-in swap works](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md)
- [how PrivateSend works in Axe Wallet](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-privatesend.md)
- [check Axe Wallet masternode status](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
