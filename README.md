# Trust Poker — beta builds

Build output of the Trust Poker closed beta: fully on-chain No-Limit Texas Hold'em with mental-poker cryptography (no dealer, no server).

- **Play in the browser:** https://russkiy78.github.io/trust-poker-beta/ (desktop Chrome, Edge, Firefox or Brave; 8 GB RAM recommended).
- **Desktop app:** see [Releases](https://github.com/russkiy78/trust-poker-beta/releases) — `desktop-*` releases carry the Linux AppImage/deb and the Windows installer with `SHA256SUMS`. Installers are unsigned during the beta, so Windows SmartScreen will warn. The Linux build needs glibc 2.39+ (e.g. Ubuntu 24.04+).
- **Testnet only** (Arc Testnet, chain 5042002). **Play chips only** — nothing here has monetary value. Gas is testnet USDC from https://faucet.circle.com.
- This repository holds **build artifacts only**: the web client (`site/`, deployed to GitHub Pages by `.github/workflows/pages.yml`), ZK artifacts and desktop installers in Releases. The source code is not published.
- The ZK proving keys are **beta keys**: one private contribution by the developer on top of a public beacon, not a trusted-setup ceremony. They must never be used with real value.
