![Axe Wallet download guide](assets/axe-wallet-guide-article-banner.png)

# How to Download Axe Wallet for Windows, macOS and Linux

Get the official Axe Wallet release file for your operating system.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Download the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you start.

Open the official Axe Wallet release page and choose one file: the Windows setup file, the macOS disk image, or the Linux archive. Each file is built for one system, so pick the match for your computer. Compare the file name and SHA-256 value with the release page before you open it.

<!-- ARTICLE-BODY-BEGIN -->

## Choose the release file for your computer

Axe Wallet ships one file for each desktop system. The Windows file is the setup program, the macOS file is a disk image, and the Linux file is a zip archive. Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> link on the official release page and ignore copycat pages that ask for a seed phrase or a payment.

The release page lists the exact file name and its SHA-256 value for each system. Keep that page open while you download so you can compare the value after the file arrives. A download from a chat message or a search advert is not an official source.

## Match the file to the operating system

Windows users need the `.exe` setup file. macOS users need the `.dmg` disk image. Linux users need the `.zip` archive that contains the `axe-qt` launch file. If you pick the wrong file, the system will refuse to open it or show an unknown format warning, so return to the release page and choose again.

The system requirements are simple: Windows 10 (1909) or later 64-bit, macOS 12 or later, or a 64-bit Ubuntu 20.04 system or equivalent. A free SSD with at least 20 GB helps the first sync finish without disk pressure. If you want to compare checks before you install, use the <a href="https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md">verify the official Axe Wallet download</a> checklist.

## Check the hash before you open the file

Open a terminal or PowerShell window in your Downloads folder and compute the SHA-256 hash of the file. The result must match the value on the release page exactly. A single different character means the file is not the published release, so delete it and download again from the official page.

Do not disable antivirus software to force a file open. If the hash matches and the system still warns about an unknown publisher, follow the platform note in the install guide. The hash check is the fastest way to prove that you have the file the project published.

## Install and finish the first launch

With a verified file, move to the guide for your system. Windows users can follow the <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-windows.md">Axe Wallet Windows install steps</a> to run the setup program and open the app.

Mac users can follow the <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-macos.md">Axe Wallet macOS install guide</a> to mount the disk image and approve the first launch.

Linux users can follow the <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-linux.md">Axe Wallet Linux install guide</a> to extract the archive, set the launch file executable, and start the wallet. On every platform, create the wallet and write down the 12-word seed phrase before you send any AXE to it.

## Keep the release page for future updates

Bookmark the official release page instead of a downloaded installer. When a new release is published, the page shows the new files and hashes, and you can compare the version in Help > About Axe Core. The same page is the only place you need for downloads and update checks.

If a search result or social post sends you to a different download page, close it and come back to the release page. The project does not ask you to type a seed phrase on a download page or in a support chat.

## FAQ

### Which file should I pick if I use more than one system?

Download one file for each computer that will run Axe Wallet. Keep the files separate and check each hash against the same release page.

### Can I install the wallet on a computer with no internet?

Yes, you can copy a verified installer to an offline computer and install it there. The wallet still needs a connection when you want to sync or send transactions.

### Why does the Windows file name not match the version in my wallet?

The version in Help > About Axe Core and the file name on the release page should match for a clean install. If they differ, your app is from another build and you should reinstall from the release page after making a seed backup.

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

- [install Axe Wallet on Windows](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-windows.md)
- [install Axe Wallet on macOS](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-macos.md)
- [install Axe Wallet on Linux](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-install-linux.md)
- [verify the official Axe Wallet download](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md)
