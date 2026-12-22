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
