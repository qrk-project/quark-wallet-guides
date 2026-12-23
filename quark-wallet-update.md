![Quark Wallet update guide](assets/quark-wallet-guide-article-banner.png)

# How to Update Quark Wallet to the Latest Version

Replace the app, keep the data folder, and check the version and sync.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The latest version is <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">Quark Wallet v0.10.7.5</a>, the current release for Windows, macOS and Linux.

To update Quark Wallet, back up wallet.dat, quit the wallet, remove the old application only, and install the current release. Your data folder stays in place, and the new version opens the same wallet.dat file. Let the wallet sync after it starts.

<!-- ARTICLE-BODY-BEGIN -->

## Check your current version

Open Quark Wallet and read the version in the About item of the Help menu. The current release is v0.10.7.5. If you run that version, you do not need to install anything.

If you are not sure which file to download for your system, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md">Quark Wallet download page guide</a> lists the Windows, Mac and Linux files.

## Back up before you update

Open the File menu and choose Backup Wallet. Save the copy of wallet.dat to a separate drive or folder. This takes one step and protects your keys if anything goes wrong during the update.

For extra safety before any version change, read the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> and confirm the saved file opens.

## Replace the app and keep the data

1. Quit Quark Wallet.
2. On Windows, uninstall Quark Wallet from Settings. On Mac, drag the app to the Trash. On Linux, replace the unpacked folder.
3. Do not delete the data folder. On Windows it is %APPDATA%\Quarkcoin, on Mac it is ~/Library/Application Support/Quarkcoin, and on Linux it is ~/.quarkcoin.
4. Run the installer for the current release.
5. Open Quark Wallet. It finds wallet.dat in the data folder and shows your addresses and balance once it is in sync.

The installer to run is the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for your system.

The current release creates a timestamped copy of wallet.dat in the folder you choose before it touches any wallet data.

If you want a clean start without deleting files, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-reinstall.md">reinstall guide</a> shows how to keep the data folder.

## Confirm the update worked

Open the About item again and check that the version reads v0.10.7.5. Look at the status bar: connections should rise and the block height should move.

If the height stays still, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> confirms the folder was not moved.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md">setup checklist</a> covers the remaining steps after the first start.

## FAQ

### Do I have to remove my old wallet before installing?
Remove the old application, not the data folder. Back up wallet.dat first, then install the new release. The wallet keeps your keys and settings.

### Will the update delete my QRK?
No. Your QRK stays on the Quark blockchain and your keys stay in wallet.dat. The update replaces the application and leaves the data folder alone.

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
- [Quark Wallet download overview](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Reinstall Quark Wallet without losing QRK](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-reinstall.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
