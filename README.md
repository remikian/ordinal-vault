# 🟧 OrdinalVault

> **Bitcoin-Native NFT Treasury & Liquidity Protocol**
> Securely vault, trade, stake, and fractionalize NFTs—backed by Bitcoin via Stacks.

---

## 📌 Overview

**OrdinalVault** is a smart contract protocol designed for managing Bitcoin-native NFTs as productive financial assets. It allows users to mint collateral-backed NFTs, fractionalize ownership for liquidity, earn passive income through staking, and participate in a trustless NFT marketplace—all secured by Bitcoin via the [Stacks](https://www.stacks.co) smart contract layer.

Built with **Clarity**, the protocol enforces immutable logic, conservative collateralization, and automated yield—all while maintaining transparency and composability.

---

## 🔐 Key Features

* **Collateral-Backed NFT Minting**
  Users must lock STX collateral to mint NFTs, ensuring over-collateralization and economic security.

* **Fractional Ownership & Liquidity**
  NFTs can be split into fungible shares, enabling liquidity and partial ownership transfers.

* **Staking & Yield Generation**
  NFTs can be staked to earn protocol-defined yields, distributed in STX.

* **Trustless Peer-to-Peer Marketplace**
  Built-in decentralized NFT trading with fee distribution and atomic transfers.

* **Bitcoin Security via Stacks**
  All logic is executed via Clarity on Stacks, inheriting finality from Bitcoin’s L1 chain.

---

## ⚙️ System Architecture

```txt
                     ┌────────────────────────────┐
                     │        OrdinalVault        │
                     │  (Clarity Smart Contracts) │
                     └────────────┬───────────────┘
                                  │
               ┌──────────────────┼──────────────────┐
               │                  │                  │
       ┌───────▼───────┐  ┌───────▼────────┐ ┌───────▼────────┐
       │ NFT Registry  │  │ Marketplace     │ │ Staking Engine │
       └───────┬───────┘  └────────┬────────┘ └───────┬────────┘
               │                   │                  │
        ┌──────▼─────┐      ┌──────▼──────┐    ┌──────▼───────┐
        │ Collateral │      │ Listings DB │    │ Yield Tracker│
        │   Vault    │      └─────────────┘    └──────────────┘
        └────────────┘
```

Each NFT and associated function (stake, fractionalize, transfer, trade) interacts directly with isolated but interoperable components within the contract logic.

---

## 📜 Contract Architecture

### 1. **Core Constants & Parameters**

Defined values include:

* `min-collateral-ratio`: Default 150% (u150)
* `protocol-fee`: 2.5% (u25 basis points)
* `yield-rate`: Annual staking yield at 5% (u50)
* Ownership, overflow protection, and URI validation included.

---

### 2. **NFT Registry (`tokens`)**

* Stores ownership, metadata URI, staking status, collateral amount, and fractional share count.
* Minting requires transferring collateral to the protocol vault.
* Transfers are restricted for staked NFTs.

---

### 3. **Marketplace (`token-listings`)**

* Listing creation requires ownership and NFT to be unstaked.
* Atomic purchase triggers:

  * Buyer → Seller payment
  * Fee → Protocol treasury
  * NFT → Buyer transfer
  * Listing → Deactivation

---

### 4. **Fractional Ownership (`fractional-ownership`)**

* Enables tracking of share balances per address per NFT.
* Share transfers are fully on-chain and permissionless.
* Overflow-protected and recipient-validated.

---

### 5. **Staking & Rewards (`staking-rewards`)**

* Yield is block-based: calculated using an annual rate divided across ~52,560 blocks/year.
* Unstaking auto-claims yield and resets staking status.
* STX yield is distributed directly from the contract vault.

---

## 🔄 Data Flow Summary

### NFT Minting

1. User calls `mint-nft` with URI + collateral.
2. Contract validates URI and ensures sufficient balance.
3. STX is locked, NFT metadata stored.
4. NFT ID returned to user.

### NFT Purchase

1. Buyer calls `purchase-nft`.
2. Payment transferred to seller.
3. Protocol fee transferred to vault.
4. NFT ownership updated.
5. Listing deactivated.

### Fractionalization

1. User holds fractional shares via `transfer-shares`.
2. Each share owner can track their holdings individually.
3. Shares can be freely transferred or accumulated.

### Staking Rewards

1. On `stake-nft`, staking data is initialized.
2. `calculate-rewards` computes yield based on block height.
3. `unstake-nft` auto-claims yield.
4. Rewards paid in STX to the NFT owner.

---

## 🧪 Testing & Deployment

> **Clarity Contract Name:** `ordinal-vault`

### Recommended Tools

* [Clarinet](https://docs.hiro.so/clarinet): For local dev/testing.
* [Stacks Explorer](https://explorer.stacks.co): For on-chain inspection.
* [Hiro Wallet](https://www.hiro.so/wallet): To interact with deployed contract.

### Deployment Notes

* Ensure the deploying wallet funds the contract with adequate STX to support collateral locking and reward distribution.
* Protocol parameters (collateral ratio, fees) are fixed unless extended in governance logic (not included here).
* Consider DAO governance for dynamic protocol management (future version).

---

## 🔐 Security Considerations

* Overflow protection via `safe-add` and manual asserts.
* Disallows self-transfers to contract principal.
* URI validation ensures metadata integrity.
* Contract does not custody external tokens or NFTs—only those minted through the protocol.

---

## 📄 Future Enhancements (Ideas)

* DAO governance for parameter updates.
* Oracle integration for off-chain NFT valuation.
* Cross-chain NFT collateral (e.g., via bridging Ordinals).
* Support for ERC-721 import via wrapped tokens.

---

## 👨‍💻 Contributing

Pull requests, audits, and testing help are welcome.

To run tests:

```bash
clarinet test
```

Please follow best practices and Clarity conventions. For major proposals, open an issue first to discuss scope.

---

## 🧾 License

MIT License. Open to commercial and institutional integrations with proper attribution.

---

## 📬 Contact

For partnerships, audits, or integrations, contact the core team via [Stacks Discord](https://discord.gg/stacks) or reach out via GitHub Issues.
