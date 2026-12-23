![Quark Wallet command line options guide](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Command Line Options Explained

Use -datadir, -reindex, -rescan and -salvagewallet with confidence.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Flags in this guide apply to the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and its quark-qt program.

Start quark-qt with an option to change the data folder, rebuild the block index, rescan the chain for keys, or recover a damaged wallet file. Use one option at a time, close the wallet first, and back up wallet.dat before any flag that writes to the wallet data.

<!-- ARTICLE-BODY-BEGIN -->

## How to start quark-qt with options

On Linux, open a terminal in the unpacked folder and run ./quark-qt followed by the option. On Windows, create a shortcut to quark-qt.exe and add the option to the Target field after the program path. On Mac, start the app from a terminal inside the app bundle.

Only run one wallet instance at a time. Close any open Quark Wallet window before you start the program with an option.

## Data and chain flags

| Option | What it does | When to use it |
| --- | --- | --- |
| -datadir=PATH | Uses PATH as the data folder | Keep wallet.dat on another drive or a USB stick |
| -reindex | Rebuilds the block index from the blocks on disk | Reindex stuck or a corrupt block index |
| -rescan | Scans the blockchain for wallet transactions | Restored wallet shows an empty balance |

The -datadir option is explained with the per-system folder paths in the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">Quark Wallet data folder guide</a>.

If the wallet loops on reindex after a restart, the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-reindex-stuck.md">reindex stuck fix</a> shows the safe order: back up wallet.dat, move blocks and chainstate aside, then let the wallet rebuild.

## Recovery flags

The -salvagewallet option tries to recover keys from a damaged wallet file. Before you use it, copy wallet.dat to a safe place and keep the copy. Start the wallet with -salvagewallet and wait for it to finish. Then check your addresses and balance.

Use -salvagewallet when other steps failed and you still have the damaged file. The <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md">stuck transaction guide</a> explains the simpler checks to try first when a payment stays pending.

## RPC and the release build

Developers who connect to the wallet over RPC add -server and the RPC options, then connect on port 8372. The <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-rpc-port.md">RPC connection guide</a> lists the settings and a test call.

All flags belong to the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>; older files on disk can lack the fixes in this build.

## FAQ

### Why did my coins get stuck and how do I use -salvagewallet?
Close the wallet, back up wallet.dat, then start quark-qt with -salvagewallet and wait for it to finish. Check the balance after the wallet syncs.

### Is -reindex safe for my keys?
Yes. -reindex rebuilds chain data from blocks on disk and does not change wallet.dat. Back up the file first as a habit.

<!-- ARTICLE-BODY-END -->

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


## Related guides
- [Reindex stuck fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-reindex-stuck.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Quark Wallet RPC connection guide](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-rpc-port.md)
- [Stuck transaction guide](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
