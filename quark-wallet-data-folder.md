![Quark Wallet data folder guide](assets/quark-wallet-guide-article-banner.png)

# Where Quark Wallet Keeps wallet.dat and Blockchain Data

Find the data folder, wallet.dat and chain files on Windows, Mac and Linux.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The folder paths in this guide match the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>.

Quark Wallet keeps wallet.dat and its chain data in one data folder per system. Windows uses %APPDATA%\Quarkcoin, macOS uses ~/Library/Application Support/Quarkcoin, and Linux uses ~/.quarkcoin. The wallet.dat file inside that folder holds your keys, and blocks and chainstate hold the blockchain.

<!-- ARTICLE-BODY-BEGIN -->

## Data folder path on each system

| System | Data folder | How to open it |
| --- | --- | --- |
| Windows | C:\Users\YourName\AppData\Roaming\Quarkcoin | Press Windows + R, type %APPDATA%\Quarkcoin, press Enter |
| macOS | ~/Library/Application Support/Quarkcoin | Finder: Go > Go to Folder, paste the path, press Return |
| Linux | ~/.quarkcoin | Open the home folder, show hidden files, open .quarkcoin |

The folders are hidden by default on every system. On Linux, press Ctrl + H in your file manager to show hidden folders.

## What each file does

| File or folder | Purpose | Needed for a restore |
| --- | --- | --- |
| wallet.dat | Holds your keys | Yes |
| blocks | Copy of the blockchain | No, the wallet downloads it again |
| chainstate | Blockchain state for fast lookup | No |
| quarkcoin.conf | Optional settings you create | Only if you wrote one |
| peers.dat, debug.log | Peer list and activity log | No |

Because wallet.dat holds the keys, copying that single file to a separate drive is the most important backup step. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> shows the backup steps.

All of these paths and file names belong to the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, macOS and Linux.

## Why the folder can look like it moved after an upgrade

A new release can change where it looks for its data folder, and Windows hides AppData by default. After an upgrade, the wallet.dat file can look missing when it is still in %APPDATA%\Quarkcoin. Use the quick open shortcut in the table above before you search the whole disk.

If you plan to move the wallet to another computer, read the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-move-new-computer.md">move to a new computer guide</a> so you copy wallet.dat while the wallet is closed.

## Use the right folder for restore and reinstall

When you restore a backup, wallet.dat must sit inside this data folder and must carry the exact name wallet.dat. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md">Quark Wallet restore guide</a> shows the file placement step by step.

When you reinstall the app, leave the data folder untouched. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-reinstall.md">reinstall guide</a> explains which item to remove and which to keep.

## FAQ

### Where are my QRK stored?
Your QRK are entries on the Quark blockchain. The keys that spend them are in wallet.dat inside the data folder, and that file is what you back up.

### Where is quark wallet.dat?
In the data folder for your system: %APPDATA%\Quarkcoin on Windows, ~/Library/Application Support/Quarkcoin on Mac, and ~/.quarkcoin on Linux. The file name must be exactly wallet.dat.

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
- [Move Quark Wallet to a new computer](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-move-new-computer.md)
- [Quark Wallet restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md)
- [Reinstall Quark Wallet without losing QRK](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-reinstall.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
