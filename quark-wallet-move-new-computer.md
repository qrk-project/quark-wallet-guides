![Quark Wallet move to new computer guide](assets/quark-wallet-guide-article-banner.png)

# How to Move Quark Wallet to a New Computer

Back up wallet.dat, install the release, restore the file, and sync.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Install the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on the new computer before you restore.

To move Quark Wallet to a new computer, quit the wallet on the old computer, copy wallet.dat to a USB drive or a second folder, install Quark Wallet on the new computer, and put wallet.dat into the data folder there. Start the wallet and let it sync. Your addresses and QRK appear once the chain catches up.

<!-- ARTICLE-BODY-BEGIN -->

## Back up wallet.dat on the old computer

Quit Quark Wallet on the old computer. Open the File menu first and choose Backup Wallet if the wallet is still running, then close the app. Copy the fresh wallet.dat from the data folder to a USB drive.

One wallet.dat works on all three operating systems, so the copy moves from Windows to Mac to Linux without conversion. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">backup guide</a> shows where the file sits on the old machine.

## Install Quark Wallet on the new computer

Get a fresh copy of the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for the new system and run it. On Windows, open the .exe installer. On Mac, open the .dmg file and drag the app to Applications. On Linux, unpack the .zip archive.

Start the wallet once so it creates the data folder, then close it before you copy the old wallet.dat in. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder reference</a> lists the exact path for each system.

## Put wallet.dat in place and sync

1. Close Quark Wallet on the new computer.
2. Open the data folder for the new system.
3. Replace the new wallet.dat with the copy from the old computer. Keep the name exactly wallet.dat.
4. Start Quark Wallet and wait for the block height to reach the network tip.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md">Quark Wallet restore guide</a> covers the file placement and the rescan step if the balance does not appear at once.

## Run the wallet from a USB drive

Quark Wallet can run from a USB drive on any computer with a single setting. Start the wallet with the -datadir option pointing to a folder on the USB drive, for example -datadir D:\quarkwallet. The wallet keeps wallet.dat and its chain data in that folder, so the same drive works on another machine.

Close the wallet before you unplug the drive. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md">setup checklist</a> covers the first-run steps on the new machine.

## FAQ

### Can I use the same wallet on Windows and Mac?
Yes. Quark Wallet uses the same wallet.dat file on Windows, macOS and Linux, so you can copy it between systems.

### Do I need to copy the blocks folder too?
No. Copy wallet.dat only. The new computer downloads the blockchain again, or you can use signed snapshot import to shorten the sync.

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
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Quark Wallet restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md)
- [Quark Wallet data folder reference](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [New Quark Wallet setup checklist](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
