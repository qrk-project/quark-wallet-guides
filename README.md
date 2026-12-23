![Quark Wallet guides for download, install and setup](assets/quark-wallet-setup-install-guides-hub-banner.png)

# Quark Wallet Guides: Download, Install and Setup

Step-by-step guides for Quark Wallet on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


> Every guide starts with the same first step: install the current Quark Wallet release from the block above.

## What this guide set covers

Quark Wallet is the official desktop wallet for the original Quark (QRK) cryptocurrency network. It runs as a full node on Windows, macOS and Linux, keeps keys in wallet.dat on your computer, encrypts them with a passphrase, and swaps QRK to USDT in the wallet. There is no account and no recovery phrase.

These 17 guides take a new owner from the first download to everyday use. They show how to check the release file, choose the right installer for your system, set up a fresh wallet, read the first sync, send QRK, swap to USDT, and keep the wallet working across updates and computers. Each page gives a short answer first, then the steps in order, then the next action. Where a guide mentions a command, it shows the exact line to copy and a manual route beside it. When you only need one page, open the guide that matches your task below.

## Guides by need

### Download, install and update

The [Quark Wallet download and install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md) puts all three platforms in one checklist, from the checksum check to the first launch. If you use one system, the platform pages show the same steps with the matching screens: follow the [Windows install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-windows.md), the [Mac install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-macos.md), or the [Linux install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-linux.md).

When a new version ships, the [Quark Wallet update guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-update.md) explains how the installer keeps wallet.dat in place and how to confirm the new build started. If an install went wrong, the [reinstall without losing QRK guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-reinstall.md) shows how to start clean while you keep the wallet file.

### First-run setup and daily use

The [Quark Wallet setup checklist](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md) covers the first launch: data folder, passphrase, backup and a small test receive. The [first sync time guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md) explains what the block download is doing and how to read the height counter. Before you receive QRK, lock the wallet with the [passphrase encryption walkthrough](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md).

For payments, the [send and receive QRK guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md) shows addresses, confirmations and the fee step, and the [QRK to USDT swap guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-swap-usdt.md) shows the in-wallet exchange flow.

### Files, moves and tools

The [data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md) lists where wallet.dat and the blockchain live on each system. When you change computers, follow the [move to a new computer guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-move-new-computer.md). For advanced control, the [command line options guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md) explains the flags the wallet reads.

### Background and comparisons

The [Quark Wallet vs Bitcoin Core comparison](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-vs-bitcoin-core.md) sets the two full-node wallets side by side. The [Quark Coin mining guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-mining.md) shows how miners send block payouts to a wallet address, and the [What is Quark Coin explainer](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md) covers the coin, its ticker and how the wallet holds it.

## Common problems and quick fixes

| Symptom | First step | Full guide |
| --- | --- | --- |
| Height counter stays still | Restart the wallet and read the status bar | [Quark Wallet not syncing](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md) |
| Connections show zero | Check the firewall and peer list | [No connections fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-connections.md) |
| "No block source available" | Confirm the release, then rebuild chain data | [No block source available](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-block-source.md) |
| Payment stays pending | Look up the transaction ID in the wallet | [Stuck transaction fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md) |

The first fix for any of these is to install the [current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest) over your existing copy. Your wallet.dat and passphrase stay as they are.

## Questions people ask

### Which file do I download for my system?
Windows uses the .exe installer, macOS uses the .dmg disk image, and Linux uses the .zip archive that holds the quark-qt launch file. The [download and install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md) lists all three with their checksums.

### Do I need an account to use Quark Wallet?
No. There is no account, no email sign-up and no recovery phrase. The wallet creates wallet.dat on your computer on first launch.

## How to install Quark Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe">quark-wallet-v0.10.7.5-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `a880a84c6b0c4c0a0aeeca9c0475aa3cfa7699999cc45eacff90b393ac714dfa`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg">quark-wallet-v0.10.7.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip && unzip -o app.zip && chmod +x quark-qt && ./quark-qt
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip">quark-wallet-v0.10.7.5-linux.zip</a>.
2. Extract the archive.
3. Run `quark-qt`.

Check the download: run the command below and compare the result with `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739`.

```bash
sha256sum app.zip
```


## About and license

These guides describe Quark Wallet, the official desktop wallet for the original Quark (QRK) network, published by the Quark Project under the MIT license. For backup and safety guides, see the [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md).
