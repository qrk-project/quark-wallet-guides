![Quark Wallet mining payout guide](assets/quark-wallet-guide-article-banner.png)

# How to Mine Quark Coin and Send Payouts to Quark Wallet

Set a payout address, mine QRK, and see the reward in your wallet.

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


Hold your mining payouts in the <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">current Quark Wallet release</a> on Windows, macOS or Linux.

To mine Quark Coin to Quark Wallet, create or open your wallet, copy a receiving address, and use that address as the payout address in your miner or pool settings. When the pool sends a payout, it arrives as a normal QRK transaction in your wallet after the wallet is synced.

<!-- ARTICLE-BODY-BEGIN -->

## What quark coin mining is

Quark coin mining is the process that adds new blocks to the Quark blockchain and rewards the miner with QRK. Miners can work alone or join a pool, and the pool sends each reward to the payout address you give it. Rewards land in whichever wallet controls that address.

For the wider view of the coin and its chain, read <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md">what Quark Coin and QRK are</a>.

## Set the payout address in Quark Wallet

1. Install the release and wait for the wallet to finish syncing the blockchain.
2. Open the Receive tab and copy a receiving address.
3. Paste that address into the payout or worker configuration of your miner or pool.
4. Save the setting and start mining.

Use one address per miner or pool so you can tell payouts apart. The address belongs to your wallet.dat, and the <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md">data folder guide</a> shows where that file sits on each system.

## Check your payout in the wallet

Pool payouts appear in the Transactions list like any other receive. If the pool shows a completed payout and the wallet does not, open the address audit view in Quark Wallet. It lists every address in wallet.dat and whether it has received QRK, and checks each against the network.

For a missing reward, the <a href="https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-pool-payout-missing.md">pool payout missing fix</a> walks through the check on the pool side, the address side and the wallet side.

## Send mined QRK after it confirms

After a reward reaches at least one confirmation, you can send it. Open the Send tab, paste the destination address, enter the amount, and confirm. The <a href="https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md">QRK send and receive guide</a> explains the confirmation states in the Transactions list.

Get the wallet and miner-ready release from <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest">Quark Wallet v0.10.7.5</a>.

## FAQ

### Do I need a separate mining wallet?
No. Quark Wallet receives pool and solo mining payouts at any of its receiving addresses. Use a dedicated receiving address if you want to track mining income.

### What is quark coin mining?
Quark coin mining adds new blocks to the Quark chain and pays QRK to the block finder. Pool miners receive their share as a regular transaction to the payout address.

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
- [Pool payout missing fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-pool-payout-missing.md)
- [What is Quark Coin and how does Quark Wallet hold it](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md)
- [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md)
- [QRK send and receive guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md)
- [Download the current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest)
