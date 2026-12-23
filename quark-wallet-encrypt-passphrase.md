![Quark Wallet passphrase encryption guide](assets/quark-wallet-guide-article-banner.png)

# How to Encrypt Quark Wallet with a Passphrase

Protect the keys in wallet.dat with a passphrase and keep a fresh backup.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Passphrase encryption is built into the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, macOS and Linux.

Open the Settings menu in Quark Wallet, choose Encrypt Wallet, and enter a passphrase you can remember. A passphrase locks the keys in wallet.dat, so nobody can spend your QRK without it. After encryption, save a new backup copy of wallet.dat to a separate drive.

<!-- ARTICLE-BODY-BEGIN -->

## Why the passphrase matters

Your keys live in wallet.dat inside the data folder. Without encryption, anyone who copies that file can spend your QRK. With a passphrase, the thief also needs the passphrase. Quark Wallet has no recovery phrase, so the passphrase and the wallet file together are your whole security model.

If you have not created the wallet yet, start with the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md">new wallet setup checklist</a> so you create the wallet and set the passphrase in the right order.

## Encrypt Wallet from Settings

1. Open Quark Wallet.
2. Open Settings and choose Encrypt Wallet.
3. Enter the passphrase twice. The strength meter shows whether the passphrase is weak, fair or strong.
4. Confirm the warning that there is no recovery phrase. Write the passphrase somewhere safe away from the computer.
5. Wait for the wallet to finish encrypting the keys.

The menu items are part of the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, Mac and Linux. When you change a passphrase later, use Settings, then Change Passphrase.

## Save a fresh backup after encryption

Encrypting rewrites the key data in wallet.dat. Open the File menu, choose Backup Wallet, and save the new copy to a separate drive. A backup taken before encryption still needs the old state, so do not mix the two.

Follow the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md">Quark Wallet backup guide</a> to store the file and test that it opens.

## Keep the passphrase safe

Store the passphrase away from the computer, for example in a password manager or on paper in a locked place. Do not send it in a message or type it on a website. If the passphrase is lost, the wallet cannot be opened.

Read the <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-password-forgotten.md">forgotten passphrase guide</a> carefully before you change or remove anything in the wallet.

The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">Quark Wallet safety guide</a> covers the habits that keep keys and passphrases private.

## FAQ

### My Linux wallet has no encrypt option in the menu. What do I do?
Older builds lacked the menu item. Install the current release, open Settings, and choose Encrypt Wallet. Then take a new backup of wallet.dat.

### Can I remove the passphrase later?
Yes. Open Settings, choose Change Passphrase, enter the current passphrase, and leave the new passphrase fields empty. Then save a fresh backup of wallet.dat.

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
- [New Quark Wallet setup checklist](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md)
- [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md)
- [Quark Wallet password forgotten](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-password-forgotten.md)
- [Is Quark Wallet safe to use](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
