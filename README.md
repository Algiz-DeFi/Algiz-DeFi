# 🛡️ Algiz Wallet
> **Single-Use Recovery for Non-Custodial Wallets**
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Chain: Scroll](https://img.shields.io/badge/Chain-Scroll-yellow.svg)](https://scroll.io)
[![Standard: ERC-4337](https://img.shields.io/badge/Standard-ERC--4337-green.svg)]
(https://eips.ethereum.org/EIPS/eip-4337)
[![Status: Early Development](https://img.shields.io/badge/Status-Early%20Development-orange.svg)]()
---
## What is Algiz?
Algiz is a non-custodial ERC-4337 Account Abstraction wallet that replaces seed phrases and social
guardians with a cryptographically-enforced, **single-use recovery system**.
When a user loses access to their wallet:
- They verify identity via email + 2FA
- Receive a **15-minute, single-use recovery token**
- A **24-hour timelock** begins — they can cancel if the request is unauthorized
- Keys rotate automatically — the token is **cryptographically destroyed** after use
- The wallet address never changes. Only the signing key rotates.
**No seed phrases. No guardians. No collusion risk.**
---
## The Problem
| Recovery Method | Attack Surface |
|---|---|
| Seed phrases (MetaMask) | Lost or stolen = permanent loss |
| Social guardians (Argent, Safe) | Guardian collusion, trust degradation, coordination overhead |
| Passkeys (Coinbase Wallet) | Cloud dependency — Apple/Google control recovery |
| **Algiz** | **Single-use token + 24hr cancellation. Burns after use.** |
---
## How It Works
```
User loses access
↓
Verify identity (Email + 2FA)
↓
Backend issues single-use recovery token (valid 15 min)
↓
Smart contract verifies token + marks nonce as consumed on-chain
↓
24-hour timelock activates (user can cancel anytime)
↓
New owner key activated + old key revoked
↓
Token cryptographically destroyed — cannot be reused
↓
New recovery path established automatically
```
---
## Architecture
```
┌─────────────────────────────────────────────────────┐
│ Mobile App (React Native) │
│ Wallet UI · dApp Browser · Recovery Flow │
└──────────────────────┬──────────────────────────────┘
│
┌──────────────────────▼──────────────────────────────┐
│ Backend Service (Node.js/Express) │
│ Identity Verification · Token Issuance · Audit │
│ PostgreSQL · Redis · SendGrid · TOTP 2FA │
└──────────────────────┬──────────────────────────────┘
│
┌──────────────────────▼──────────────────────────────┐
│ Smart Contract Layer (Scroll zkEVM) │
│ │
│ ┌─────────────────┐ ┌──────────────────────────┐ │
│ │ AlgizSmartAcct │ │ RecoveryModule.sol │ │
│ │ (ERC-4337) │◄─┤ Single-use nonce │ │
│ │ Key rotation │ │ Timelock enforcement │ │
│ │ Batch tx │ │ Rate limiting │ │
│ └────────┬────────┘ └──────────────────────────┘ │
│ │ │
│ ┌────────▼────────┐ ┌──────────────────────────┐ │
│ │ AccountFactory │ │ Paymaster Contract │ │
│ │ CREATE2 deploy │ │ Gas sponsorship │ │
│ └─────────────────┘ └──────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```
---
## Smart Contract Interfaces
### IAlgizWallet
```solidity
interface IAlgizWallet {
function owner() external view returns (address);
function rotateOwner(address newOwner) external;
function execute(
address to,
uint256 value,
bytes calldata data
) external returns (bytes memory);
function executeBatch(
address[] calldata targets,
uint256[] calldata values,
bytes[] calldata datas
) external returns (bytes[] memory);
}
```
### IRecoveryModule
```solidity
interface IRecoveryModule {
function initiateRecovery(
address wallet,
address newOwner,
bytes32 nonce,
bytes calldata proof
) external;
function executeRecovery(bytes32 requestId) external;
function cancelRecovery(bytes32 requestId) external;
function usedNonces(bytes32 nonce) external view returns (bool);
function recoveryRequests(bytes32 requestId)
external
view
returns (RecoveryRequest memory);
}
```
---
## Tech Stack
**Mobile**
- React Native (Expo)
- Secure Enclave key storage
- Biometric authentication
**Backend**
- Node.js / Express
- PostgreSQL + Redis
- SendGrid (OTP delivery)
- TOTP 2FA
**Blockchain**
- ERC-4337 Account Abstraction
- Scroll zkEVM (primary chain)
- Ethereum, Base, Arbitrum (planned)
- Solidity smart contracts
---
## Security Properties
| Property | Mechanism |
|---|---|
| Non-replayability | On-chain nonce invalidation — consumed tokens cannot be reused |
| Temporal binding | 15-minute token expiration |
| Forward security | Mandatory key rotation after every recovery |
| Collusion elimination | No guardian relationships exist in the system |
| Cancellation window | 24-hour timelock before execution |
| Rate limiting | Per-wallet, per-IP, per-identity limits enforced on-chain and off-chain |
---
## Development Status
> ⚠️ **This project is in early development.** Smart contract implementation is pending pre-seed funding. All
interface specifications, architecture, and backend scaffolding are actively being built.
| Component | Status |
|---|---|
| Technical whitepaper | ✅ Published — algiz.tech |
| Smart contract interfaces | ✅ Deployed|
| Backend service | ✅ Active |
| Mobile app mockups | ✅ Complete |
| Smart contract implementation | ⏳ Pending funding |
| Security audit #1 | ⏳ Q2 2026 |
| Testnet deployment | ✅ Live on Scroll Sepolia |
| Security audit #2 | ⏳ Q3 2026 |
| Mainnet launch | ⏳ Q3 2026 |
---
## Team
| Name | Role | GitHub |
|---|---|---|
| Moses Ukuti | CEO & Co-Founder | [@Moukuti](https://github.com/Moukuti) |
| Daniel Agbeni | CTO & Co-Founder | [@DanielAgbeni](https://github.com/DanielAgbeni) |
| Eden Oyekola | CQO & Co-Founder | — |
| Wycliffe Osano | Advisor — Developer Relations, Hackquest | — |
| Keiko Desu | Advisor — Full Stack & Blockchain Developer | — |
| Nikodem Zelenak | Technical Advisor — Full Stack & Blockchain Developer | [@Digoska](https://github.com/Digoska) |
---
## Whitepaper
Full technical specification, threat model, security analysis, and smart contract architecture available at:
**[algiz.tech](https://algiz.tech)**
---
## Links
- 🌐 Website: [algiz.tech](https://algiz.tech)
- 🐦 Twitter: [@Algiz_Defi](https://twitter.com/Algiz_Defi)
- 📧 Email: Algiz-labs@proton.me
---
## License
MIT License — see [LICENSE](LICENSE) for details.
All smart contract code will be published as open-source public goods for the ERC-4337 ecosystem.
---
<p align="center">Built with 🛡️ by the Algiz team · Lagos, Nigeria</p>
