![Axe Wallet sync troubleshooting guide](assets/axe-wallet-guide-article-banner.png)

# Axe Wallet Sync Not Working: How to Fix It

Check progress, peers, the build, and the data folder in that order.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Run the current build from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you change any sync setting.

Axe Wallet can look stuck during its first sync because a full chain download takes time. Check the status bar for peer count and block progress first. If the build is old or the data folder is damaged, update or move the folder and start a clean retry.

<!-- ARTICLE-BODY-BEGIN -->

## Check the first sync before you treat it as a fault

A fresh Axe Wallet install syncs from the start, and a normal first sync takes about 1 to 3 hours on an SSD with broadband. The status bar at the bottom shows peer count, lock state, and block progress. A slow start is normal while the app finds peers and headers.

Leave the wallet open while it syncs and keep the computer awake. If the progress bar moves and the peer count is above zero, let it finish. Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> link when you are ready to update, because an old build can stall at a height that the network passed.

## Confirm the build and network settings

Check Help > About Axe Core for the version. Compare it with the release page and install the current release if your build is older. A wrong or outdated client can sit at the same block while the rest of the network moves on. If you need the platform steps, the <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md">Axe Wallet download guide</a> lists the correct file for each system.

Check your internet connection, local firewall, and clock time. The wallet needs outbound access to the AXE peer network. If you use a proxy or VPN, make sure it allows the connection; a proxy that blocks peer traffic can leave the wallet at zero peers.

## Move or clear the data folder for a clean retry

Close Axe Wallet before you touch the data folder. The default paths are `%APPDATA%\AxeCore` on Windows, `~/Library/Application Support/AxeCore` on macOS, and `~/.axecore` on Linux. Make a copy of `wallet.dat` first, then move the chain data out of the folder and start the app again.

Do not delete the seed phrase or the wallet file as part of a sync fix. If you only want a clean chain index, keep the wallet file and remove the blocks and chainstate data. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-data-folder-uninstall.md">Axe Wallet data folder and uninstall steps</a> show which files belong to the wallet and which belong to the app.

## Update old builds that stop at one block

If the wallet stops at the same block on every restart, update to the current release. Close the app, install the new release over the old version, and open it again with the data folder in place. The updated client can continue from the existing chain data and asks for no new seed phrase.

When a chain has a protocol change, an old client cannot follow the network. The release page notes the current build and hash. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-update-release.md">Axe Wallet update guide</a> gives the backup and install order so you keep the wallet file intact.

## Check connectivity and disk space

A wallet with free disk space and a working network usually recovers after a restart. Check that the drive has at least 20 GB free, because the chain data grows over time. If the app cannot write to the data folder, close it and fix the folder permissions before you try again.

If the status bar stays at zero peers for a long time, restart the app and check the firewall. For a network issue, wait for the connection to return and let the client reconnect. Do not install an unknown client to fix a peer problem.

## FAQ

### Why does the wallet show no peers after opening?

It can take a short time to find peers after launch. Check your internet connection and firewall, then restart the app and watch the peer count in the status bar.

### Can I close the wallet while it syncs?

Closing the wallet pauses the sync. You can open it later and the client continues from the stored chain data, but it will take longer to reach the current block.

### Do I need to delete the wallet file to fix sync?

No. Keep `wallet.dat` and the seed phrase safe. Move only the chain data if you need a clean sync retry.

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

- [check the download for your system](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md)
- [find the data folder and uninstall safely](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-data-folder-uninstall.md)
- [update Axe Wallet to the current release](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-update-release.md)
- [download the latest Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
