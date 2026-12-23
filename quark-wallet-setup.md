![Quark Wallet setup checklist](assets/quark-wallet-guide-article-banner.png)

# How to Set Up a New Quark Wallet

Create the wallet, set a passphrase, take a backup, and start the sync.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Set up every new wallet from the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> so you start on the latest version.

To set up a new Quark Wallet, install the current release, open the app, accept or choose your data folder, set a strong passphrase, and save a backup copy of wallet.dat to a separate drive. Then leave the wallet open while it syncs the Quark blockchain. There is no account and no sign-up.

<!-- ARTICLE-BODY-BEGIN -->

## Start with a clean install

Download the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for your system and run it. When the wallet opens for the first time, it creates a data folder and a new wallet.dat file.

Not sure which file matches your computer? The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md">Quark Wallet install overview</a> lists the Windows, Mac and Linux files in one place.

On a system where you already had a wallet, do not start fresh. Restore the existing file instead so you keep your QRK and addresses.

## Choose the data folder

The wallet asks where to keep its data folder. Accept the default unless your startup disk is short on space. The default paths are %APPDATA%\Quarkcoin on Windows, ~/Library/Application Support/Quarkcoin on Mac and ~/.quarkcoin on Linux.

If you choose another folder, use the same folder at every launch. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">Quark Wallet data folder reference</a> shows how to find wallet.dat in each location.

## Set a passphrase

Open Settings and choose Encrypt Wallet. Pick a passphrase you can remember and store it safely. The wallet shows a clear notice that there is no recovery phrase, so the passphrase and wallet.dat together are what protect your QRK.

The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md">passphrase encryption walkthrough</a> covers the strength meter and how to change the passphrase later.

## Save your first backup

Open the File menu and choose Backup Wallet. Save a copy of wallet.dat to a separate drive or a second folder. This copy is now your recovery plan for a failed computer.

After the backup, follow the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup checklist</a> to confirm the copy works.

## Let the first sync finish

Leave the wallet open while it downloads the Quark blockchain. The status bar shows connections and block height. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md">first sync guide</a> explains what happens during the download and how long it takes.

## FAQ

### Do I need an account to use Quark Wallet?
No. Quark Wallet has no account, email address or sign-up. Installing it creates a wallet.dat file on your computer, and that file is your wallet.

### What should I do first after setup?
Set the passphrase, save a backup of wallet.dat, and wait for the wallet to reach the current block height before you receive QRK.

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
- [Encrypt Quark Wallet with a passphrase](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md)
- [Quark Wallet backup checklist](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [First sync guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md)
- [Quark Wallet data folder reference](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
