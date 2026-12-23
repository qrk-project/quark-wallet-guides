![Quark Wallet QRK to USDT swap guide](assets/quark-wallet-guide-article-banner.png)

# How to Swap QRK to USDT in Quark Wallet

Open the swap, read the details, confirm, and check the USDT address.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


The QRK to USDT swap takes place inside the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>.

QRK-to-USDT swaps take place inside Quark Wallet. Open the Swap tab, enter the QRK amount, read the rate, fee and receiving details, and confirm only when every field is correct. Check the USDT receiving address before you confirm the swap.

<!-- ARTICLE-BODY-BEGIN -->

## Open the swap in Quark Wallet

QRK-to-USDT swaps take place inside Quark Wallet. Open the Swap tab in the current release, choose QRK as the coin you give and USDT as the coin you receive, and type the amount. The wallet shows the swap details before anything is sent.

Wait for the wallet to finish syncing first. The status bar should show the current block height. If the height is still climbing, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> confirms your wallet state is intact while you wait.

## Check the swap details before you confirm

1. Read the QRK amount you give and the USDT amount you receive.
2. Check the rate and the fee shown in the wallet.
3. Check the USDT receiving address character by character.
4. Confirm the swap only when all three details match what you expect.

The wallet presents these details for the swap you are about to make. If anything looks different from what you entered, close the window and start again. After a swap, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md">QRK send and receive guide</a> shows how to move the remaining QRK.

## Protect the wallet while you swap

Treat the passphrase and wallet.dat like cash. Never upload wallet.dat, share the passphrase, or type a private key on a website. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">Quark Wallet safety guide</a> explains what to keep private.

To see how the wallet compares with a plain full-node client, read the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-vs-bitcoin-core.md">Quark Wallet vs Bitcoin Core comparison</a>.

## After the swap

The swap history in the wallet shows the state of each exchange. Wait until the swap shows as complete before you treat the USDT as final. The USDT stays at the receiving address you confirmed during the swap, so record that address.

If you need to start over with a new wallet, get the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> and follow the restore steps instead of creating a fresh file.

## FAQ

### Where does the QRK-to-USDT swap take place?
The swap takes place inside Quark Wallet. The wallet shows the rate, fee and receiving details before you confirm.

### Do I need a separate exchange account for the swap?
No. QRK-to-USDT swaps take place inside Quark Wallet, so you confirm the swap in the same app that holds your QRK.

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
- [Quark Wallet send and receive guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md)
- [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [Quark Wallet vs Bitcoin Core](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-vs-bitcoin-core.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
