![Quark Wallet Linux install guide](assets/quark-wallet-guide-article-banner.png)

# How to Install Quark Wallet on Linux

Unpack the archive, start quark-qt, and let the wallet sync.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Use the Linux archive from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on x64 Linux systems.

Quark Wallet for Linux comes as a ready-to-run archive. Download quark-wallet-v0.10.7.5-linux.zip, unpack it, run quark-qt from the unpacked folder, and let the wallet sync the Quark blockchain. You do not need to compile anything or add a software repository.

<!-- ARTICLE-BODY-BEGIN -->

## Unpack the Linux archive

Open a terminal in your Downloads folder and unpack the .zip file into a folder you can keep, such as ~/Applications/quark. The archive contains the quark-qt program and its support files.

Get a fresh copy from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> if the archive is missing.

If you picked a file for another system, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md">download and install overview</a> shows all three platform files.

## Start quark-qt

1. Open a terminal in the unpacked folder.
2. Make the program executable if it is not already: chmod +x quark-qt
3. Start the wallet: ./quark-qt
4. On first launch, accept the default data folder or choose your own.
5. Leave the wallet open while it downloads the Quark blockchain.

The wallet does not need root rights. Do not start it with sudo, because that creates data files owned by root and causes permission errors later. If you need command line flags, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md">command line options guide</a> explains -datadir and the chain flags.

## Add a desktop launcher

Create a launcher in your desktop menu editor that points to the quark-qt file inside the folder you chose. Use the same folder every time so the wallet finds its data folder. On Linux the data folder is ~/.quarkcoin, and wallet.dat inside it holds your keys.

If the window does not appear or you see a permission error, read the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> and check the folder permissions before you try again.

## Update on Linux

Download the new Linux archive and unpack it over the old folder, or into a new folder and point your launcher there. Leave ~/.quarkcoin in place. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md">setup checklist</a> covers the passphrase and first backup steps for a new wallet.

## FAQ

### Is there a Quark wallet for Linux?
Yes. Quark Wallet ships an official Linux archive with the quark-qt program inside. Download it from the release block above, unpack it, and run quark-qt.

### Which Linux systems does the release support?
The Linux build targets x64 systems such as Ubuntu 20.04 or later and equivalent distributions, and it needs a desktop session for the graphical wallet.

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
- [Quark Wallet command line options](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-command-line-options.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [New Quark Wallet setup checklist](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
