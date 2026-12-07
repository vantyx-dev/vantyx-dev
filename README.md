<p align="center"><img src="assets/banner.jpg" alt="Vantyx: offline keys, quantum-safe, agents on duty"></p>

<h3 align="center">An offline, post-quantum vault on Robinhood Chain, with AI agents that can only spend what the vault allows.</h3>

<p align="center">
  <a href="https://vantyxvault.com">vantyxvault.com</a> ·
  <a href="https://vantyxvault.com/#download">Download</a> ·
  <a href="https://vantyxvault.com/try/">Try it in your browser</a> ·
  <a href="https://www.npmjs.com/package/vantyx-cli">vantyx-cli</a> ·
  <a href="https://x.com/vantyxvault">X</a>
</p>

---

**Vantyx Vault** is a desktop app (macOS, Windows, Linux) that makes your seed phrase and post-quantum keys on your own computer, with no network permission at all. Approvals leave the machine as animated QR codes. The contract on chain checks every approval itself, in the mode you pick:

| Mode | What the contract checks |
|---|---|
| **Fast** | a hash-chain link, committed and revealed |
| **Strict** | a Winternitz one-time signature under a Merkle root |
| **NIST** | the vault's **ML-DSA-65** signature (FIPS 204), verified in full on chain |

Keys: ML-DSA-65 (FIPS 204) signs every action, SLH-DSA-128s (FIPS 205) signs the vault's birth and key rotations, ML-KEM-768 (FIPS 203) seals the status the vault reads back. Online agents get scoped allowances (daily cap, total cap, expiry, optional fixed recipient); a guardian can only evacuate everything to an address the owner fixed.

### Open source

The contracts, with their 31 tests: **[vantyx-dev/vantyx-contracts](https://github.com/vantyx-dev/vantyx-contracts)**. The desktop app, the companion and the Rust core are in a private repository that [token holders can read](https://vantyxvault.com/holders/).

### On chain, source-verified

| | Address |
|---|---|
| ML-DSA-65 verifier (same address on every network) | [`0xC1680509D97f5BAc8e00b6C67391FF95334f0530`](https://repo.sourcify.dev/4663/0xC1680509D97f5BAc8e00b6C67391FF95334f0530) |
| Demo vault in NIST mode, Robinhood Chain | [`0x65d57c9134602600c3fe43a07b451cfb367441bf`](https://explorer.mainnet.chain.robinhood.com/address/0x65d57c9134602600c3fe43a07b451cfb367441bf) · [ML-DSA-verified transfer](https://explorer.mainnet.chain.robinhood.com/tx/0xe805bee56ff6a72d02263c0818ad8310bee9c10c6cfe8f4e647d4c7bfb62b576) |
| Demo vault, Robinhood Chain | [`0x4Cbb56C67E82E1E7F56dC6e90D4cE96A8BEcB7dc`](https://repo.sourcify.dev/4663/0x4Cbb56C67E82E1E7F56dC6e90D4cE96A8BEcB7dc) |
| Demo vaults on Ethereum, Base, Arbitrum, OP Mainnet, BNB Chain, Polygon | [links on the site](https://vantyxvault.com/#check-offline) |
| $VANTYX token, Robinhood Chain | [`0x0A232614Fae63F364edec7E2a4Dff1D88B220C48`](https://explorer.mainnet.chain.robinhood.com/address/0x0A232614Fae63F364edec7E2a4Dff1D88B220C48) |

### Don't trust the label, check it

- **How every release is tested**: installers opened on clean Windows and Linux machines, the Linux build run with no network at all (0 connection attempts), every app command run end to end against the contract: [vantyxvault.com/proof/tests.txt](https://vantyxvault.com/proof/tests.txt)
- **Internal security review** (by the team, not an external audit), its findings and fixes: [vantyxvault.com/proof/review.txt](https://vantyxvault.com/proof/review.txt)
- No external audit yet: keep only small amounts in a vault until there is one.

### Logo

| | Raw link |
|---|---|
| <img src="logo/vantyx-logo.png" width="72"> | `https://raw.githubusercontent.com/vantyx-dev/vantyx-dev/main/logo/vantyx-logo.png` (1000×1000) |
| <img src="logo/vantyx-mark.png" width="72"> | `https://raw.githubusercontent.com/vantyx-dev/vantyx-dev/main/logo/vantyx-mark.png` (1024×1024, transparent) |
