![Quark Wallet send and receive guide](assets/quark-wallet-guide-article-banner.png)

# How to Send and Receive QRK in Quark Wallet

Get an address, send QRK, and know when the payment is confirmed.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Send and receive QRK on the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> once the wallet is in sync.

To receive QRK, copy a receiving address from the Receive tab and share it with the sender. To send QRK, open the Send tab, paste the destination address, enter the amount, and confirm. A transaction usually confirms within minutes, and the wallet shows its state in the Transactions list.

<!-- ARTICLE-BODY-BEGIN -->

## Get a receiving address

Open the Receive tab and copy an address. Your receiving address is safe to share; wallet.dat, your passphrase and private keys are not. Give the address only to the person or service that sends you QRK.

Wait until the block height matches the network tip before you rely on a new address. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md">first sync guide</a> explains how to read the height in the status bar.

## Send QRK from the Send tab

1. Open the Send tab.
2. Paste the destination address and check every character.
3. Enter the amount in QRK.
4. Review the fee and the total shown before you confirm.
5. Confirm the send and wait for the transaction to appear in the Transactions list.

The send wizard in the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> selects coins and splits a large amount into several inputs when needed, so the wallet does not refuse a payment as too large.

If a send is still waiting after several minutes, the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md">stuck transaction fix</a> shows how to check it.

## When a send looks refused or too large

A large payment can use many small coins from earlier receives. The send wizard handles the split and tells you the fee before you confirm. If the wallet reports "transaction too large", read the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-too-large.md">transaction too large fix</a>.

## Confirmations and timing

A Quark transaction usually confirms within minutes. The Transactions list shows whether a payment is pending or confirmed. Wait for at least one confirmation before you treat a payment as settled, and wait for a few more for a large amount.

If you want to hold a stablecoin after a payment, the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-swap-usdt.md">in-wallet QRK to USDT swap</a> runs inside Quark Wallet.

## FAQ

### How long does a Quark transaction take to confirm?
Most transactions confirm within minutes. The Transactions list shows the pending state until a block includes the payment.

### How many confirmations does a Quark transaction need?
One confirmation is enough to treat a payment as settled for small amounts. For a large amount, wait for several confirmations before you release goods or services.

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
- [Stuck transaction fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md)
- [Transaction too large fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-too-large.md)
- [Swap QRK to USDT inside Quark Wallet](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-swap-usdt.md)
- [First sync guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
