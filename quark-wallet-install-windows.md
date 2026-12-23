![Quark Wallet Windows install guide](assets/quark-wallet-guide-article-banner.png)

# How to Install Quark Wallet on Windows

Run the Windows installer, open the wallet, and start syncing QRK.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Use the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for every new install on Windows.

To install Quark Wallet on Windows, download quark-wallet-v0.10.7.5-win.exe, open the file, and finish the setup steps. If Windows SmartScreen shows a warning, choose More info and then Run anyway. Start Quark Wallet from the Start menu and let it sync the Quark blockchain.

<!-- ARTICLE-BODY-BEGIN -->

## Before you run the Windows installer

Check that you have a 64-bit Windows 10 (1909) or later computer and free disk space for the Quark blockchain and the wallet data folder. Save the installer to your Downloads folder or any folder you can find again.

If you do not have the installer yet, <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">download the current Quark Wallet release</a> and save it to your Downloads folder.

If you are not sure which file belongs to your system, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md">Quark Wallet download overview</a> lists all three platform files in one place.

## Run the Windows installer

1. Open quark-wallet-v0.10.7.5-win.exe.
2. If SmartScreen appears, choose More info, then Run anyway.
3. Finish the setup steps and wait for the installer to close.
4. Open Quark Wallet from the Start menu. If Windows asks for permission, allow the app to run.
5. Leave the wallet open while it connects and downloads the blockchain.

After the first launch, create a passphrase and take a backup. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md">new wallet setup checklist</a> lists the order of those steps and the folder path Windows uses for wallet.dat.

## If Windows cannot find a DLL when you launch

A clean install from the current release bundles everything the app needs. If you see an error about a missing DLL, do not copy files into System32. Close the error, then follow the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-dll-missing.md">DLL missing fix for Quark Wallet</a> and reinstall from the release file above.

## Where the wallet keeps your keys

On Windows, the data folder is %APPDATA%\Quarkcoin, which is C:\Users\YourName\AppData\Roaming\Quarkcoin. The folder is hidden by default. Open it by pressing Windows + R and typing %APPDATA%\Quarkcoin.

The wallet.dat file inside that folder holds your keys, and you can copy it to a safe place at any time. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">Quark Wallet data folder guide</a> explains every file in the folder and the path on Mac and Linux too.

## FAQ

### Why is there no Start Menu entry for my wallet on Windows?
The Start menu entry is created for the account that ran the installer. If you installed the wallet under another Windows account, open the app from its install folder or install it again under your own account.

### Does the wallet need extra software on Windows?
No. The Windows installer from the current release includes the libraries Quark Wallet needs to start and connect.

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
- [New Quark Wallet setup checklist](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md)
- [Fix a missing DLL error](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-dll-missing.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
