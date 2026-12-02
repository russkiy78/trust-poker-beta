# Trust Poker — beta builds

No-Limit Texas Hold'em that runs entirely on a blockchain: the cards are shuffled and dealt with cryptography and zero-knowledge proofs, so there is no server and no dealer to trust.

## Play

- **In the browser:** https://russkiy78.github.io/trust-poker-beta/ (a desktop or laptop with Chrome, Edge, Firefox or Brave; 8 GB of memory recommended).
- **Desktop app** for Windows, macOS and Linux:

<!-- downloads:start -->
**Desktop app 0.4.164** ([release notes](https://github.com/russkiy78/trust-poker-beta/releases/tag/v0.4.164), [all versions](https://github.com/russkiy78/trust-poker-beta/releases)):

| System | Download | Size |
|---|---|---|
| **Windows** 10 or 11 (64-bit) | [trust-poker-0.4.164-windows-x64-setup.exe](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.4.164/trust-poker-0.4.164-windows-x64-setup.exe) (installer) | 2.6 MB |
| **macOS** with Apple Silicon (M1 and newer) | [trust-poker-0.4.164-macos-arm64.dmg](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.4.164/trust-poker-0.4.164-macos-arm64.dmg) (disk image) | 2.9 MB |
| **macOS** with an Intel processor | [trust-poker-0.4.164-macos-x64.dmg](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.4.164/trust-poker-0.4.164-macos-x64.dmg) (disk image) | 3.1 MB |
| **Linux**, any distribution (x86-64) | [trust-poker-0.4.164-linux-x86_64.AppImage](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.4.164/trust-poker-0.4.164-linux-x86_64.AppImage) (AppImage) | 82.4 MB |
| **Linux**: Debian, Ubuntu, Mint (x86-64) | [trust-poker-0.4.164-linux-amd64.deb](https://github.com/russkiy78/trust-poker-beta/releases/download/v0.4.164/trust-poker-0.4.164-linux-amd64.deb) (.deb package) | 3.8 MB |
<!-- downloads:end -->

The release notes explain how to install on each system, including the warnings Windows and macOS show for apps that are not signed yet.

## About the beta

- **Arc Testnet only** (chain 5042002). You play with free test USDC from https://faucet.circle.com; nothing here has monetary value.
- The zero-knowledge proving keys are **beta keys**: one private contribution by the developer on top of a public beacon, not a trusted-setup ceremony. Never use them with real money.
- This repository holds **build output only**: the web client (`site/`, deployed to GitHub Pages by `.github/workflows/pages.yml`), the cryptographic files (`zk-*` releases, unpacked into the site at deploy time) and the desktop installers (`v*` releases). The source code is not published.
