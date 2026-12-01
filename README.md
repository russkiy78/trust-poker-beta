# Trust Poker — beta builds

No-Limit Texas Hold'em that runs entirely on a blockchain: the cards are shuffled and dealt with cryptography and zero-knowledge proofs, so there is no server and no dealer to trust.

## Play

- **In the browser:** https://russkiy78.github.io/trust-poker-beta/ (a desktop or laptop with Chrome, Edge, Firefox or Brave; 8 GB of memory recommended).
- **Desktop app** for Windows, macOS and Linux:

<!-- downloads:start -->
See the [latest release](https://github.com/russkiy78/trust-poker-beta/releases/latest).
<!-- downloads:end -->

The release notes explain how to install on each system, including the warnings Windows and macOS show for apps that are not signed yet.

## About the beta

- **Arc Testnet only** (chain 5042002). You play with free test USDC from https://faucet.circle.com; nothing here has monetary value.
- The zero-knowledge proving keys are **beta keys**: one private contribution by the developer on top of a public beacon, not a trusted-setup ceremony. Never use them with real money.
- This repository holds **build output only**: the web client (`site/`, deployed to GitHub Pages by `.github/workflows/pages.yml`), the cryptographic files (`zk-*` releases, unpacked into the site at deploy time) and the desktop installers (`v*` releases). The source code is not published.
