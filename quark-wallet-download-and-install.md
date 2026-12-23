![Quark Wallet download and install guide](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet Download and Install for Windows, macOS and Linux

Pick your platform file, verify it, and install the current release.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The steps on this page use <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">the current Quark Wallet release</a> for Windows, macOS and Linux.

Quark Wallet is free. Download the one file that matches your computer, open it, and let the wallet sync the Quark blockchain. The current release is v0.10.7.5 for Windows, macOS and Linux. This guide shows which file to pick, how to install it, and how to verify the download before you open it.

<!-- ARTICLE-BODY-BEGIN -->

## Which Quark Wallet file you need

Pick the file that matches the computer in front of you. Windows uses the .exe installer, Mac uses the .dmg disk image, and Linux uses the .zip archive with the quark-qt program inside. The file names, requirements and checksums sit in the download block above.

For a Windows PC, follow the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-windows.md">Windows install steps</a> screen by screen.

On an Apple computer, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-macos.md">Mac install walkthrough</a> covers the disk image and the Applications folder.

On Linux, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-linux.md">Linux archive setup guide</a> shows how to unpack the file and start the wallet.

## Install the release on your system

1. Get the file for your operating system from the download block above.
2. On Windows, open the .exe file and finish the setup steps. On macOS, open the .dmg file and drag Quark Wallet to Applications. On Linux, unpack the .zip archive.
3. Start Quark Wallet. On Linux, run quark-qt from the unpacked folder.
4. Leave the wallet open while it connects and downloads the blockchain.

A fresh install creates the data folder and a new wallet.dat file. Before you receive your first QRK, read <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">where Quark Wallet stores wallet.dat</a> so you know where your keys live.

If you have not downloaded the file yet, <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">download Quark Wallet v0.10.7.5</a> first and come back to this page.

## Verify the download with SHA-256

Each release file has a SHA-256 checksum in the download block above. Run the checksum command shown under the table for your platform and compare the result with the published value. If the two values match, the file is complete and unchanged.

You can also check the release page on GitHub for the same file names and checksums. Download only from this page or the release page, and never from a link in a message, an ad or a video.

## FAQ

### Is Quark Wallet free?
Yes. Quark Wallet is free to download and use. The only cost is the network fee attached to a transaction you send.

### Which Quark Wallet version should I download?
Download v0.10.7.5, the current release shown in the download block. It works on Windows, macOS and Linux and uses the same wallet.dat format on all three.

### Do I have to remove my old wallet before installing?
No. Remove only the old application, never the data folder. Back up wallet.dat first, then install the new release over the old app.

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
- [Quark Wallet Windows install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-windows.md)
- [Quark Wallet Mac install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-macos.md)
- [Quark Wallet Linux install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-linux.md)
- [Where Quark Wallet stores wallet.dat](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
