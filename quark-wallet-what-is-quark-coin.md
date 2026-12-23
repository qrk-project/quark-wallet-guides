![What is Quark Coin and Quark Wallet guide](assets/quark-wallet-guide-article-banner.png)

# What Is Quark Coin (QRK) and How Does Quark Wallet Hold It

Quark Coin, the QRK ticker, and the desktop wallet that stores its keys.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Hold QRK on your own computer with the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>.

Quark Coin, also written QuarkCoin with the ticker QRK, is a peer-to-peer cryptocurrency on the original Quark blockchain. Quark Wallet is the official desktop wallet for the Quark network. It runs as a full node and stores the keys that spend QRK in a wallet.dat file on your computer.

<!-- ARTICLE-BODY-BEGIN -->

## What Quark Coin is

Quark Coin is a cryptocurrency launched in 2013 on its own blockchain. The network is decentralized, so no company holds your coins. Holders keep the keys that control their QRK themselves, and the blockchain records every transfer.

The coin has three common names in search and in conversation: Quark, Quark Coin and QuarkCoin, and the ticker is QRK. The official desktop wallet for the network is Quark Wallet.

## How Quark Wallet holds QRK

Quark Wallet downloads the Quark blockchain, checks every block, and stores your keys in wallet.dat inside its data folder. Your QRK stays on the chain as entries tied to addresses in that file. Because the keys are local, the wallet needs no account, no email sign-up and no recovery phrase.

For a side-by-side feature table with a plain full-node wallet, read the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-vs-bitcoin-core.md">Quark Wallet vs Bitcoin Core comparison</a>.

## How to check the chain is running

Open Quark Wallet and read the status bar. It shows the peer count, the last block time and the chain height. When the height rises with recent blocks, the network is advancing. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md">Quark chain status check</a> explains each reading.

## Where QRK comes from

New QRK enters circulation through mining. Miners add blocks to the Quark chain and can send their rewards to a Quark Wallet address. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-mining.md">Quark mining and payout guide</a> shows how to set the payout address.

## Keep the wallet safe

Your keys and passphrase are the whole security model. Never share wallet.dat, the passphrase or a private key, and never type a private key on a website. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">Quark Wallet safety guide</a> lists the habits that matter.

Start with the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for Windows, macOS or Linux, then set a passphrase and take a backup.

## FAQ

### What is Quark crypto?
Quark crypto refers to Quark Coin, the QRK cryptocurrency on the original Quark blockchain. Quark Wallet is the desktop wallet for holding and sending it.

### Is Quark Coin the same as Quark Wallet?
No. Quark Coin is the cryptocurrency and its blockchain, while Quark Wallet is the desktop program that stores your keys and connects you to the network.

### Do I need to buy Quark Coin before installing the wallet?
No. Install Quark Wallet, create or restore a wallet, and wait for the sync. You can receive QRK at your address at any time.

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
- [Quark Wallet vs Bitcoin Core comparison](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-vs-bitcoin-core.md)
- [Quark chain status check](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-chain-still-alive.md)
- [Quark mining and payout guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-mining.md)
- [Quark Wallet safety guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
