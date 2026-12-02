# Trust Poker — beta builds

No-Limit Texas Hold'em that runs entirely on a blockchain: the cards are shuffled and dealt with cryptography, and the game contract checks every move, so there is no server and no dealer to trust.

## Play

- **In the browser:** https://russkiy78.github.io/trust-poker-beta/ (a desktop or laptop with Chrome, Edge, Firefox or Brave; 8 GB of memory recommended).
- **Desktop app** for Windows and Linux (on a Mac, play in the browser):

<!-- downloads:start -->
**Desktop app 0.4.188** ([release notes](https://github.com/russkiy78/trust-poker-beta/releases/tag/v0.4.188)):

| System | Download | Size |
|---|---|---|
| **Windows** 10 or 11 (64-bit) | [trust-poker-0.4.188-windows-x64-setup.exe](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.4.188/trust-poker-0.4.188-windows-x64-setup.exe) (installer) | 2.6 MB |
| **Linux**, any distribution (x86-64) | [trust-poker-0.4.188-linux-x86_64.AppImage](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.4.188/trust-poker-0.4.188-linux-x86_64.AppImage) (AppImage) | 82.5 MB |
| **Linux**: Debian, Ubuntu, Mint (x86-64) | [trust-poker-0.4.188-linux-amd64.deb](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.4.188/trust-poker-0.4.188-linux-amd64.deb) (.deb package) | 3.9 MB |
<!-- downloads:end -->

The release notes explain how to install on each system, including the warning Windows shows for apps that are not signed yet.

## About the beta

- **Plasma Testnet** (chain 9746). You play for free test dollars, USDC from https://faucet.circle.com (choose "Plasma Testnet"), and pay the network fees in free test XPL from https://openfaucet.org/ or https://faucet.quicknode.com/plasma. Nothing here has monetary value.
- The cryptography and the game contract have not been audited: never use them with real money.
- This repository holds **build output only**: the web client (`site/`, deployed to GitHub Pages by `.github/workflows/pages.yml`) and the desktop installers (releases). The source code is not published.
