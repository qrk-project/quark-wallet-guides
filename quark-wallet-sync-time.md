![Quark Wallet first sync guide](assets/quark-wallet-guide-article-banner.png)

# How Long Does a Quark Wallet First Sync Take

What the first sync downloads, how to read progress, and how to skip the wait.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The first sync runs on the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and downloads the whole Quark blockchain.

The first sync downloads and checks the full Quark blockchain, so its length depends on your connection and the computer. It can take hours on the first run. Leave Quark Wallet open while the block height climbs, and read the status bar to see connections and progress. You can shorten the wait with the signed snapshot import built into the wallet.

<!-- ARTICLE-BODY-BEGIN -->

## What the first sync downloads

Quark Wallet is a full node. On first launch it downloads every block of the Quark chain, checks each block, and stores the result in the blocks and chainstate folders inside the data folder. Until the block height matches the network tip, balances and new transactions can look wrong.

Your keys are already safe in wallet.dat during the sync. The download never changes your keys.

## Read the status bar while it runs

The status bar shows the peer count, the last block time, the chain height and a plain-language state: connected, catching up or stalled. A rising block height means the sync is working. A stalled state for more than five minutes means you should act.

If the height stops moving, the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md">Quark Wallet not syncing fix</a> walks through the checks in order.

## Skip the wait with signed snapshot import

Quark Wallet includes snapshot import with signature verification. Open the File menu, choose Import Snapshot, pick the signed Quark snapshot file, and let the wallet verify it. The wallet then reaches within a short distance of the tip and continues the normal sync from there.

Do not download blockchain bundles from forums, chat groups or strangers. Unsigned bundles can trigger a full reindex and put money at risk. A fresh copy of the wallet from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> plus signed snapshot import is the safe route.

## When the sync shows an error

The message "No block source available" means the wallet has no peer that can send blocks. Read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-block-source.md">no block source fix</a> for the checks that clear it.

The blocks and chainstate folders live in the data folder. If you want to confirm where they are stored on your system, see the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder locations</a> before you move anything.

## Check the network is moving

Open the status bar and compare the block height with the last block time. A rising height with recent blocks means the network is advancing. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md">Quark chain status check</a> explains what each reading means.

## FAQ

### How long does the first sync take?
A full sync takes hours on a typical home connection. The status bar shows the current height and last block time so you can see progress. Snapshot import reduces the wait to a short catch-up.

### Can I skip the first sync with bootstrap.dat or a blockchain download?
Use the signed snapshot import in the File menu instead of outside bundles. It verifies the snapshot before use and then syncs the remaining blocks normally.

### Can I use the wallet while it syncs?
You can open the wallet and view addresses, but wait for the height to match the tip before you trust balances or send QRK.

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
- [Quark Wallet not syncing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md)
- [No block source available fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-block-source.md)
- [Quark Wallet data folder locations](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Quark chain status check](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
