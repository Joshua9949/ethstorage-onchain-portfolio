# EthStorage Portfolio — Deploy State (LIVE 2026-12-22)

- Wallet (fresh, Sepolia-only): 0xD28FbaCaAe49a4Bf96BaDa1e1AD74c1dc54776Da
- Balance before: 0.05 Sepolia ETH (Google Cloud faucet, Joshua claimed)
- Balance after: 0.0498112763252891 Sepolia ETH
- Total spent: 0.0001887236747109 Sepolia test ETH ($0 real money)
- Chain: Sepolia 11155111 only. Tx RPC: https://ethereum-sepolia-rpc.publicnode.com (chainId 0xaa36a7 verified). Download retry RPC that worked: https://sepolia.drpc.org
- FlatDirectory: 0xdE8CAee00Fc66700AA11511ed980D6d50bD8D695
- Create tx: 0x2d696cd66e2532a0194a822a12bc314030ca2edf959026280ccb52ceba135bcd
- Upload txs (blob, keys have no dist/ prefix):
  - index.html: 0x5af7aa69c496083bd362a4f0900a3c21974bd1d153c41c0945034453cfb331d1
  - proofs.json: 0x605a515ec416286cc8504352c84bd49f30e563058e81e7b8e80eea619bf9262c
  - proofs.md: 0x8984a303aa178c0f65887091ee9eec510a9098b1c00e9072e7f56e2c994aa997
  - CLI reported upload cost: 0.000170069264800434 ETH, 9.490234375 KB, 3 files/3 chunks
- Default-entrance tx (index.html): 0xee2475bf8a9715502b595aba0ff6f4cfbbc53d7ea6bacc480d16bc4bae72ea5d
- w3link URL: https://0xde8caee00fc66700aa11511ed980d6d50bd8d695.3333.w3link.io/
- web3:// URL: web3://0xdE8CAee00Fc66700AA11511ed980D6d50bD8D695:3333/
- Download-back verified: YES — index.html, proofs.md, proofs.json all byte-identical to dist/ (SHA-256 match; copies in verify/). Note: first download attempts via publicnode timed out for 2 files; retry via sepolia.drpc.org succeeded.
- Gateway verified: YES — HTTP 200 for /, /index.html, /proofs.md, /proofs.json on 2026-12-22. Gateway injects its web3url patch script into HTML (only difference from local file); title/links/content otherwise match.

Rule: reuse this ONE FlatDirectory + wallet for all future updates. Never create a second store for this portfolio.

- GitHub repo: https://github.com/Joshua9949/ethstorage-onchain-portfolio
- X proof post (Joshua posted): https://x.com/Joshua_Akande17/status/2135399093224542617

## V2 update (2026-12-22 evening, Joshua approved)
- Updated proof wall: 8 cards (added Axiom/OpenVM winner proof, Lighter devnet, LitVM LiteForge both rounds, EthStorage itself). Local dist/ replaced with v2; v1 archived in dist-v1/ and verify-v1/.
- Upload txs (blob, same FlatDirectory 0xdE8CAee00Fc66700AA11511ed980D6d50bD8D695, Sepolia 11155111, publicnode RPC):
  - index.html: 0xae9570ee475deab47a5677dcb8279cf44cf23d61bccd93597f7671c8010f33ee
  - proofs.json: 0x540214e738db58296a97bfba9cf44e0f0520b5d406f5da3b47c962b4315ca371
  - proofs.md: 0xc097ba516ca1248664369820629348fb7df1123e8d484d76c1c3a3d4be925d2b
  - CLI cost: 0.000168225647856878 test ETH, 13.38 KB, 3 files. Default entrance already index.html (not re-set).
- Balance: 0.0498112763252891 -> 0.0496430506774322 Sepolia ETH (spent 0.0001682256478569, $0 real).
- Download-back (sepolia.drpc.org): all 3 files byte-identical SHA-256 vs new dist/ (index f1e6e752…, proofs.md cdfb0797…, proofs.json 847911c7…); copies in verify/.
- Gateway verified: HTTP 200 for / (17,381 B, title "Joshua — Builder · On-chain Portfolio", OpenVM/Lighter/LitVM cards present) and /proofs.md (200, 1,979 B) on 2026-12-22. V2 is serving, not stale v1.

## V5 update (2026-12-23 evening, Joshua approved "Rebuild the proof wall with all today's projects, then upload")
- Proof wall v5: 13 cards (12 projects + open source). Added vs live v2 (8 cards): Base Closest Second Wins, Base Claim Rescue x402 seller, Shelby Proof Vault + Evidence Locker, Fhenix Sealed Closest Second Wins (Arbitrum Sepolia), Optimum stream gateway + measurement. Arc card updated with app repo; Shelby card with X proof post. (v3/v4 were prepared locally, never uploaded; v2 archived in dist-v2/, verify-v2/.)
- Upload txs (blob, same FlatDirectory 0xdE8CAee00Fc66700AA11511ed980D6d50bD8D695, Sepolia 11155111, publicnode RPC):
  - index.html: 0x2f54ecee12d5b56131f609593824a9e008007c8dd6a7090f841f599b2d127646
  - proofs.json: 0x7430ad4040bcdedb05c8d461bf7296a582291efe6070c1ad62f8a3481b108adf
  - proofs.md: 0x2888e84d38b438291b9331c9ba9120c6e9a80c1352a2d31b6112d6902a50f509
  - CLI cost: 0.000168184683174121 test ETH, 20.34 KB, 3 files. Default entrance already index.html.
- Balance: 0.0196430506570883 -> 0.0194748659739142 Sepolia ETH ($0 real).
- Download-back (sepolia.drpc.org): all 3 files byte-identical SHA-256 vs dist/ (index 117ebfaa…, proofs.md f9555bbb…, proofs.json 16e39df9…); copies in verify/.
- Gateway verified: HTTP 200 for / (13 cards incl. Shelby/Fhenix/Optimum/Base), /proofs.md (3,349 B), /proofs.json (4,726 B) on 2026-12-23.
