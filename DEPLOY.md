# EthStorage Portfolio — Sepolia Deploy (LIVE 2026-12-22)

Deployed 2026-12-22 after Joshua claimed 0.05 Sepolia ETH via Google Cloud
faucet and approved "Deploy it on Sepolia now". Full record: STATE.md.
Live: https://0xde8caee00fc66700aa11511ed980d6d50bd8d695.3333.w3link.io/

## Hard rules
- Sepolia ONLY, chain **11155111**, always pass `-c 11155111` explicitly
  (omitting `-c` defaults ethfs-cli to Ethereum mainnet — never do that).
- $0: never mainnet, never real ETH, never pay for Sepolia ETH.
- Fresh throwaway wallet below; same wallet + same FlatDirectory for
  everything, forever. Key lives only in `.env` (chmod 600, gitignored),
  never printed, never in chat.
- Chain 3333 is NOT a transaction chain — it only appears in w3link URLs.
- Public credit: "Built by Joshua." only.

## Wallet (fresh, Sepolia-only)
- Address: `0xD28FbaCaAe49a4Bf96BaDa1e1AD74c1dc54776Da`
- Sepolia balance at preparation: **0 ETH** (verified via public RPC)
- Key: `.env` in this folder (do not open/print/commit)

## What will be uploaded (dist/, 9,718 bytes total)
- `index.html` — 7,514 B, single-page portfolio/proof wall, inline CSS/JS,
  no external assets
- `proofs.md` — 1,049 B, proof links
- `proofs.json` — 1,155 B, machine-readable proofs

## Tooling (installed + verified 2026-12-22)
- `ethfs-cli 3.2.1` at `~/workspace/.npm-global/bin/ethfs-cli`
  (durable npm prefix). Verified syntax from installed CLI:
  - `ethfs-cli create -p <privateKey> -c [chainId] -r [rpc]`
  - `ethfs-cli upload -p <privateKey> -a <address> -f <file|dir> -t [type] -c [chainId] -r [rpc]`
  - `ethfs-cli default -p <privateKey> -a <address> -f <file> -c [chainId] -r [rpc]`
  - `ethfs-cli download -a <address> -f <file> -c [chainId] -r [rpc]`
- CLI's built-in Sepolia RPC is a bare IP endpoint; prefer passing an
  explicit `-r <blob-capable Sepolia RPC>` and verify it answers
  `eth_chainId = 0xaa36a7` (11155111) before sending anything.

## Faucet step (Joshua moment if captcha/login appears)
- Target: **0.05 Sepolia ETH** (0.1 comfortable). Estimate basis: EthStorage
  docs example cost 0.00149 test ETH for 52 KB upload; ours is 9.7 KB,
  plus FlatDirectory create + set-default transactions. Blob fees move, so
  keep a buffer; leftover stays for future updates to the same store.
- Faucets: https://sepoliafaucet.com/ (docs-pointed) or
  https://www.alchemy.com/faucets/ethereum-sepolia — note Alchemy's faucet
  has required a mainnet balance/activity at the same address, which a
  fresh wallet will not have; try sepoliafaucet first.
- Send test ETH ONLY to `0xD28FbaCaAe49a4Bf96BaDa1e1AD74c1dc54776Da`.
  Never pay anyone for Sepolia ETH.

## Deploy sequence (only after faucet lands + Joshua approves)
```bash
cd ~/workspace/ethstorage-portfolio
set -a; source .env; set +a   # loads PRIVATE_KEY without printing it
ETHFS=~/workspace/.npm-global/bin/ethfs-cli
RPC=<verified Sepolia RPC>    # must answer chainId 0xaa36a7

# 1. Create the FlatDirectory (the store) — save the printed address
$ETHFS create -p "$PRIVATE_KEY" -c 11155111 -r "$RPC"

# 2. Upload the whole site + proof files as blobs to that same store
$ETHFS upload -f dist -a <FLATDIRECTORY> -c 11155111 -p "$PRIVATE_KEY" -t blob -r "$RPC"

# 3. Set index.html as the default entrance
$ETHFS default -a <FLATDIRECTORY> -f index.html -c 11155111 -p "$PRIVATE_KEY" -r "$RPC"

# 4. Download back and diff against local dist/
mkdir -p verify && cd verify
$ETHFS download -a <FLATDIRECTORY> -c 11155111 -f index.html -r "$RPC"
$ETHFS download -a <FLATDIRECTORY> -c 11155111 -f proofs.md -r "$RPC"
$ETHFS download -a <FLATDIRECTORY> -c 11155111 -f proofs.json -r "$RPC"
```

## Verify in browser
- Site: `https://<FLATDIRECTORY>.3333.w3link.io/`
- Direct: `https://<FLATDIRECTORY>.3333.w3link.io/index.html`
- Proofs: `https://<FLATDIRECTORY>.3333.w3link.io/proofs.md`
- Not done until the w3link page actually loads (docs' own example
  returned 400/reverted on 2026-12-22 — verify, don't assume).

## State (deployed 2026-12-22, see STATE.md)
- FlatDirectory address: 0xdE8CAee00Fc66700AA11511ed980D6d50bD8D695
- Create tx: 0x2d696cd66e2532a0194a822a12bc314030ca2edf959026280ccb52ceba135bcd
- Upload tx(s): index.html 0x5af7aa69c496083bd362a4f0900a3c21974bd1d153c41c0945034453cfb331d1; proofs.json 0x605a515ec416286cc8504352c84bd49f30e563058e81e7b8e80eea619bf9262c; proofs.md 0x8984a303aa178c0f65887091ee9eec510a9098b1c00e9072e7f56e2c994aa997
- Default-entrance tx: 0xee2475bf8a9715502b595aba0ff6f4cfbbc53d7ea6bacc480d16bc4bae72ea5d
- w3link URL: https://0xde8caee00fc66700aa11511ed980d6d50bd8d695.3333.w3link.io/
- Download-back verified: YES, all 3 files byte-identical (SHA-256)
- Gateway verified: YES, HTTP 200 on /, /index.html, /proofs.md, /proofs.json
- Balance: 0.05 -> 0.0498112763252891 Sepolia ETH (spent 0.0001887236747109 test ETH)

## After deploy
- Keep updating the SAME FlatDirectory from the SAME wallet (re-upload
  changed files; never deploy a second store for this portfolio).
- X proof post only from real work, Joshua posts it himself.
