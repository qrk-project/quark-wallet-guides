![Quark Wallet reinstall guide](assets/quark-wallet-guide-article-banner.png)

# How to Reinstall Quark Wallet Without Losing QRK

Remove the app, keep the data folder, install fresh, and open your wallet.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Reinstall from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> so you start on the latest build.

To reinstall Quark Wallet safely, back up wallet.dat, quit the app, remove only the application, and install the current release. Leave the data folder in place. The new install finds your existing wallet.dat, and your addresses and balance return when the wallet is in sync.

<!-- ARTICLE-BODY-BEGIN -->

## Back up before you remove the application

Open the File menu and choose Backup Wallet. Save the copy of wallet.dat to a separate drive or folder. This step protects your keys even if the uninstall goes wrong.

If you are reinstalling to fix a sync problem, the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows how to confirm the saved copy opens in a test start.

## Remove the app and keep the data

1. Quit Quark Wallet.
2. On Windows, uninstall Quark Wallet from Settings. On Mac, drag the app to the Trash. On Linux, delete the old unpacked folder.
3. Do not delete the data folder: %APPDATA%\Quarkcoin on Windows, ~/Library/Application Support/Quarkcoin on Mac, ~/.quarkcoin on Linux.
4. Restart the computer if the uninstall asked for it.

The data folder holds wallet.dat, the blocks and chainstate folders and your settings. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder reference</a> lists each item so you can see that the keys stay.

## Install the current release

Download the installer for your system from the download block above. On Windows, open the .exe file and finish the setup steps. On Mac, open the .dmg file and drag Quark Wallet to Applications. On Linux, unpack the .zip archive and start quark-qt.

The installer to use is the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>, not an older copy saved on the disk. Old installers can miss the fixes in the newer build.

## Open the wallet and check the result

Start Quark Wallet and wait for the block height to reach the network tip. Open the Receive tab and check that your old addresses are listed. If the balance stays empty, the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md">restore guide</a> covers the filename rule and rescan step.

If you only wanted a newer version, an update is faster than a reinstall. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-update.md">Quark Wallet update guide</a> covers that path.

For the exact Windows install screens, see the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-windows.md">Windows install guide</a>.

## FAQ

### Will reinstalling delete my QRK?
No. Your QRK stays on the blockchain and your keys stay in wallet.dat in the data folder. Removing the app leaves that folder alone.

### Do I need to reinstall to update Quark Wallet?
No. Updating replaces only the application. Reinstall when the app itself is damaged or will not start.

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
- [Quark Wallet update guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-update.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Quark Wallet data folder reference](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Windows install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-windows.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
