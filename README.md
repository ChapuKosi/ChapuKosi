# Bhanu Jangid
**Smart Contract Developer · Open to Remote**

📧 bhanujangid0212@gmail.com · 🐙 [github.com/ChapuKosi](https://github.com/ChapuKosi) · 🐦 [@_bhanujangid](https://twitter.com/_bhanujangid) · 📍 India

---

## Summary

Solidity developer focused on protocol and DeFi infrastructure, building independently since May 2024. Delivered three end-to-end projects: a gas-optimized constant-product AMM with flash swap support and 128K-iteration fuzz testing, a UUPS upgradeable vault with namespaced storage and full upgrade lifecycle coverage, and a multi-contract escrow marketplace with dispute resolution and 35 passing tests. Strong grasp of invariant reasoning, storage layout safety, and upgrade security. Open to remote roles in DeFi protocol development or smart contract engineering.

---

## Technical Skills

| Area | Details |
|---|---|
| **Languages** | Solidity (0.8.x), Rust, Noir, JavaScript |
| **Protocol Engineering** | Constant-product AMMs (x\*y=k), flash swap callbacks, liquidity mint/burn accounting, UUPS proxy pattern (ERC1967), namespaced storage layout, state machine design, upgrade authorization, SafeERC20, ERC20 integrations, fee modeling, gas optimization (storage packing, custom errors, immutable variables, via-IR compilation) |
| **Security & Testing** | Checks-Effects-Interactions, reentrancy mitigation, invariant & fuzz testing, upgrade lifecycle testing, access control modeling, storage collision prevention, circuit breaker / pause patterns |
| **Tooling** | Foundry (forge, anvil, scripting), OpenZeppelin (standard & upgradeable v5), Git / GitHub, GitHub Actions CI |

---

## Projects

### [AMM V2 Implementation](https://github.com/ChapuKosi/AMM-V2-implementation)
*Gas-optimized Uniswap V2-style constant-product AMM — Solidity 0.8.30, Foundry — Deployed on Sepolia*

- Implemented swap, mint, burn, and flash swap logic; enforces x\*y≥k invariant with 0.3% fee adjustment
- Packed two `uint112` reserves into a single storage slot (~5,000 gas saved per update); enabled via-IR compilation to resolve stack-too-deep on `swap()`
- Applied reentrancy lock on all external entry points; minimum liquidity lock (1,000 LP tokens burned to `address(0)`) prevents price manipulation at bootstrap
- Wrote 10 unit tests + 2 invariant tests (256 rounds × 500 calls = 128,000 fuzzing iterations) verifying k never decreases and reserves always match balances — 86.25% coverage, 92.39% on main contract

**Deployed (Sepolia):** [AMMPair](https://sepolia.etherscan.io/address/0x1129472deeb4227Ec481869826805A5FeE6A6395) · [Token0](https://sepolia.etherscan.io/address/0x3064F6a8257CDe4AA21AC72c54fAC6BCDbeD5EA9) · [Token1](https://sepolia.etherscan.io/address/0xa46c790f838B6eFE0aE88f39131E752442860854)

---

### [Upgradeable Fee Vault](https://github.com/ChapuKosi/Upgradeable-Fee-Vault)
*UUPS upgradeable ERC20 vault with namespaced storage — Solidity 0.8.30, Foundry, OpenZeppelin — Deployed on Sepolia*

- Isolated vault state under a `keccak256("fee.vault.storage.v1")` namespaced slot, preventing collisions with ERC1967 proxy metadata and inherited contract storage
- Built V1 (basic deposit/withdraw) → V2 upgrade path adding configurable withdrawal delays, per-transaction limits, and pause mechanism; V2 strictly appends fields to preserve slot alignment
- Used `reinitializer(2)` to ensure V2 init runs exactly once post-upgrade; owner-only `_authorizeUpgrade()` blocks unauthorized upgrades — verified by test
- 7-test upgrade lifecycle suite validates state continuity (balances & owner preserved), V2 restriction enforcement, and unauthorized upgrade rejection

**Deployed (Sepolia):** [Proxy](https://sepolia.etherscan.io/address/0xd09511d3b8A1744b6C4d2Cb3DA5024c7C49aaC48) · [V1 Implementation](https://sepolia.etherscan.io/address/0x9113058E5081c26E18D64846e972521BB461e978) · [V2 Implementation](https://sepolia.etherscan.io/address/0xE1763ae89c4DF7E024991Ad46f14F2d684D0222C) — *live V1→V2 upgrade on-chain*

---

### [Decentralized Escrow Marketplace](https://github.com/ChapuKosi/Decentralized-Escrow-Marketplace)
*P2P escrow system with arbitration — 4 contracts, Solidity 0.8.20, OpenZeppelin — Deployed on Sepolia*

- Factory pattern deploys isolated `Escrow.sol` instances; 6-state machine (Created → Accepted → Completed / Disputed → Resolved [Buyer/Seller/Split]) with strict transition guards
- Supports ETH and ERC20 payments via SafeERC20; `ArbitratorRegistry` manages reputation-based arbitrator pool with configurable fees and automatic deactivation for inactivity
- Gas-optimized with custom errors, immutable variables, struct packing, and event-over-storage pattern — ~25% aggregate gas reduction; circuit breaker pause on factory
- 35 tests across `Escrow.t.sol` (18) and `EscrowFactory.t.sol` (17); 100% pass rate covering all state transitions, access control, timelock claims, and edge cases

**Deployed (Sepolia):** [EscrowFactory](https://sepolia.etherscan.io/address/0x5B52F51fB270031Fe449f86e6949Aa369565410E) · [ArbitratorRegistry](https://sepolia.etherscan.io/address/0xA48b6d1657db2A11A1f6247E0C27636bD5eD1D0f) · [MockUSDC](https://sepolia.etherscan.io/address/0x5b3DacaeDBFe64857385282764DD6B627114F05f) · [MockDAI](https://sepolia.etherscan.io/address/0x3D0BAD555a7Aa8Eee2fe863985c920c9886F4F95)

---

## Education & Background

**Cyfrin Updraft** — Structured Web3 developer program covering DeFi protocols, smart contract security, and advanced testing · *2024–2025*
- Completed Uniswap V2 & V3 deep dives, advanced Foundry testing & fuzzing, and smart contract security fundamentals — applied directly in all three portfolio projects
- Additional coursework in ZK proof basics and Noir circuits, EVM assembly, and Rust

**Independent Development** · *May 2024 – Present*
- All three projects designed and owned end-to-end: architecture, design decisions, invariant reasoning, and test strategy driven independently — with AI tooling used for implementation assistance
- Reference implementations studied: Uniswap V2 core contracts and OpenZeppelin upgradeable libraries, used to inform — not copy — implementation choices
- All work public on GitHub with CI pipelines configured on all three repositories
