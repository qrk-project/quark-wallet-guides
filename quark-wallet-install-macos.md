![Quark Wallet Mac install guide](assets/quark-wallet-guide-article-banner.png)

# How to Install Quark Wallet on Mac

Open the disk image, move the app to Applications, and let it sync.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The macOS build comes from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and works on macOS 12 or later.

To install Quark Wallet on Mac, download quark-wallet-v0.10.7.5-macos.dmg, open it, and drag Quark Wallet to the Applications folder. Open the app from Applications. On first launch, right-click the app and choose Open if macOS shows a warning, then let the wallet sync the Quark blockchain.

<!-- ARTICLE-BODY-BEGIN -->

## Open the macOS disk image

Open the downloaded .dmg file. A Finder window shows the Quark Wallet app next to the Applications folder. Drag Quark Wallet into Applications, then close the disk image window.

If you need a fresh copy of the installer, <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">get the current Quark Wallet release</a> and open the disk image again.

If you downloaded a file for the wrong system, check the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md">platform file overview</a> before you continue.

## First launch on macOS

1. Open Applications and right-click Quark Wallet, then choose Open.
2. Confirm the open prompt. This allows the app to start on this Mac.
3. Leave the wallet open while it connects and downloads the blockchain.

When the first window opens, set a passphrase and take a backup. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md">Quark Wallet setup checklist</a> shows the right order for those steps.

## Find the macOS data folder

On Mac, the data folder is ~/Library/Application Support/Quarkcoin. The Library folder is hidden. In Finder, choose Go, then Go to Folder, paste the path, and press Return. The wallet.dat file inside that folder holds your keys.

If the app closes at once or shows a crash message, do not reinstall yet. Copy wallet.dat off the Mac first, then follow the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-mac-not-opening.md">Quark Wallet Mac launch fix</a>.

## Keep the wallet updated

When a new release arrives, quit Quark Wallet, drag the old app to the Trash, and move the new app to Applications. Leave the data folder in place. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">Quark Wallet data folder guide</a> lists the Mac path and explains why the folder must stay untouched.

## FAQ

### Do I need Xcode or developer tools to install Quark Wallet on Mac?
No. The release includes the macOS app as a disk image. Open the .dmg file, drag the app to Applications, and start it from Finder.

### Can I use the same wallet.dat on Mac and Windows?
Yes. Quark Wallet uses the same wallet.dat file on macOS, Windows and Linux, so you can copy the file between systems.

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
- [Quark Wallet Mac launch fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-mac-not-opening.md)
- [New Quark Wallet setup checklist](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
