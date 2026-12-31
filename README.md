# Trust Poker — beta builds

No-Limit Texas Hold'em that runs entirely on a blockchain: the cards are shuffled and dealt with cryptography, and the game contract checks every move, so there is no server and no dealer to trust.

## Play

- **In the browser:** https://russkiy78.github.io/trust-poker-beta/ (a desktop or laptop with Chrome, Edge, Firefox or Brave; 8 GB of memory recommended).
- **Desktop app** for Windows and Linux (on a Mac, play in the browser):

<!-- downloads:start -->
**Desktop app 0.7.58** ([release notes](https://github.com/russkiy78/trust-poker-beta/releases/tag/v0.7.58)):

| System | Download | Size |
|---|---|---|
| **Windows** 10 or 11 (64-bit) | [trust-poker-0.7.58-windows-x64-setup.exe](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.7.58/trust-poker-0.7.58-windows-x64-setup.exe) (installer) | 2.7 MB |
| **Linux**, any distribution (x86-64) | [trust-poker-0.7.58-linux-x86_64.AppImage](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.7.58/trust-poker-0.7.58-linux-x86_64.AppImage) (AppImage) | 82.6 MB |
| **Linux**: Debian, Ubuntu, Mint (x86-64) | [trust-poker-0.7.58-linux-amd64.deb](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.7.58/trust-poker-0.7.58-linux-amd64.deb) (.deb package) | 4.0 MB |
<!-- downloads:end -->

The release notes explain how to install on each system, including the warning Windows shows for apps that are not signed yet.

## About the beta

- **Test money** is what the app starts with, on Plasma Testnet (chain 9746). You play for free test dollars, USDC from https://faucet.circle.com (choose "Plasma Testnet"), and pay the network fees in free test XPL from https://openfaucet.org/ or https://faucet.quicknode.com/plasma. Test money has no value.
- **Real money** is on Plasma (chain 9745): the switch at the top of the app changes to it. You play for real dollars (USDT0) and pay the network fees in XPL; what you lose there is gone. The two are kept apart: each has its own tables, game balance, nickname and invites.
- This repository holds **build output only**: the web client (`site/`, deployed to GitHub Pages by `.github/workflows/pages.yml`) and the desktop installers (releases). The source code is at https://github.com/russkiy78/trust-poker.
