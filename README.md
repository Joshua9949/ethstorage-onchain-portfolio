# On-chain Portfolio on EthStorage

A real portfolio / proof wall hosted on EthStorage and served via web3:// — no web server, no IPFS pinning. The site files live in a FlatDirectory on Ethereum Sepolia as EIP-4844 blob uploads, and resolve through the w3link gateway.

**Live:** https://0xde8caee00fc66700aa11511ed980d6d50bd8d695.3333.w3link.io/

**web3://** `web3://0xdE8CAee00Fc66700AA11511ed980D6d50bD8D695:3333/`

## What's inside

- `dist/index.html` — the portfolio itself (single file, inline CSS/JS, zero external assets): Claim Rescue, Miden private escrow and multisig, OpenVM, Lighter, LitVM, Base, Shelby, Fhenix, Optimum, and an upstream Miden web-sdk PR, each with repo and on-chain proof links (13 cards as of 2026-12-23).
- `dist/proofs.md` — the same proof links in plain markdown, stored in the same FlatDirectory.
- `dist/proofs.json` — machine-readable proof list.
- `STATE.md` — deploy record: FlatDirectory address, transaction hashes, costs, verification results.
- `DEPLOY.md` — exact deploy/update commands.

## How it was deployed (Sepolia, chain 11155111)

```bash
npm i -g ethfs-cli
ethfs-cli create -p <private-key> -c 11155111 -r <sepolia-rpc>
ethfs-cli upload -f dist -a <flatdirectory> -c 11155111 -p <private-key> -t blob -r <sepolia-rpc>
ethfs-cli default -a <flatdirectory> -f index.html -c 11155111 -p <private-key>
ethfs-cli download -a <flatdirectory> -c 11155111 -f index.html
```

Always pass `-c 11155111` explicitly — omitting the chain ID defaults ethfs-cli to Ethereum mainnet. Chain 3333 appears only in the web3:// / w3link URL; transactions happen on Sepolia.

Total cost: 0.000189 Sepolia test ETH. Downloaded files verified byte-identical (SHA-256), gateway verified HTTP 200.

One wallet, one FlatDirectory, updated over time — future files go into the same store.

Built by Joshua.
