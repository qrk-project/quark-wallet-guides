![Quark Wallet vs Bitcoin Core comparison](assets/quark-wallet-guide-article-banner.png)

# Quark Wallet vs Bitcoin Core: Feature Comparison

How two full-node desktop wallets compare, and where Quark Wallet fits.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Compare features against the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> for Windows, macOS and Linux.

Both Quark Wallet and Bitcoin Core are full-node desktop wallets that download a blockchain and store keys in a wallet.dat file on your own computer. Quark Wallet runs on the Quark (QRK) network and adds an in-wallet QRK-to-USDT swap. Bitcoin Core runs on the Bitcoin network. Each wallet serves its own chain.

<!-- ARTICLE-BODY-BEGIN -->

## Same full-node model, different network

Quark Wallet and Bitcoin Core share the cypherpunk desktop model. Each one connects to peers, validates blocks, keeps keys local and writes a wallet.dat file. Neither one asks for an account, an email address or a recovery phrase.

The difference is the chain. Quark Wallet works with the original Quark (QRK) network, and Bitcoin Core works with Bitcoin. The two wallets do not open each other's chains. To understand the coin behind the wallet, read <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md">what Quark Coin and QRK are</a>.

## Feature comparison

| Feature | Quark Wallet | Bitcoin Core |
| --- | --- | --- |
| Network | Quark (QRK) | Bitcoin |
| Full node | Yes | Yes |
| Desktop systems | Windows, macOS, Linux | Windows, macOS, Linux |
| Key storage | wallet.dat in the data folder | wallet.dat in the data folder |
| Account or email sign-up | No | No |
| Recovery phrase | No | No |
| Passphrase encryption | Yes | Yes |
| Backup Wallet in File menu | Yes | Yes |
| In-wallet stablecoin swap | QRK to USDT | No |

## Sync and first use

Both wallets download the full chain on first start, so the first sync takes time on either one. Quark Wallet shows its status in the status bar and offers signed snapshot import to shorten the wait. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md">first sync guide</a> covers the Quark side in detail.

If you also mine QRK, Quark Wallet can hold the payout address. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-mining.md">Quark mining and payout guide</a> shows how to set that up.

## Security model and next steps

Both wallets keep keys on the local disk, so the backup and passphrase habits are the same. The <a href="https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md">Quark Wallet safety guide</a> covers what to keep private.

To start with Quark Wallet, get the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a>, install it, and let the full node sync.

## FAQ

### Are Quark transactions faster than Bitcoin?
Quark uses shorter block timing than Bitcoin, so a Quark payment often confirms within minutes. Check the Transactions list in your own wallet for the confirmed state.

### Can Quark Wallet open a Bitcoin wallet.dat?
No. Quark Wallet and Bitcoin Core use different networks and separate chain data. Keep one wallet per network.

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
- [What is Quark Coin and how does Quark Wallet hold it](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md)
- [First sync guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md)
- [Quark mining and payout guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-mining.md)
- [Is Quark Wallet safe to use](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-safe.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
