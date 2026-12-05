# 0xF1 Solidity Guide

[简体中文](./README.md) · [MIT License](./LICENSE)

**50 lessons, 11 units, and 50 hands-on Foundry projects**: start with your first contract and work up to token standards, DeFi, upgradeable contracts, multisig wallets, and a cross-chain bridge.

Each lesson pairs a Chinese walkthrough with a companion Foundry project under [`foundry_projects/`](./foundry_projects/). Selected projects compare a from-scratch `raw` implementation with an OpenZeppelin-based `oz` implementation so you can see what the library handles for you. The examples are for learning, not production deployment.

![Lesson 42 DEX: forge test reports 8 passed and 0 failed](./docs/assets/forge-test-dex.gif)

A 10-second replay of the DEX test output, covering both raw and oz suites. [Foundry CI](./.github/workflows/foundry.yml) smoke-tests the first contract, ERC20, and DEX.

## Quick start

Install [Foundry](https://getfoundry.sh/introduction/installation/), then run this from the repository root:

```bash
cd foundry_projects/01_Foundry/03_First_Contract
forge install foundry-rs/forge-std@v1.16.1 --no-git
forge test
```

## Learning path

The links below open the original Chinese lessons. The [full course index](./navigation.md) also links each lesson to its companion project.

| Unit | Lessons | Jump to a lesson |
| --- | --- | --- |
| 1. Setup and first contract | 1–3 | [Why Foundry](./01_Foundry/01_Why_Foundry.md) · [Setup](./01_Foundry/02_Foundry_Setup.md) · [First contract](./01_Foundry/03_First_Contract.md) |
| 2. Solidity basics | 4–10 | [Source files](./02_basics/04_Source_File_Structure.md) · [Value types](./02_basics/05_Value_Types.md) · [Functions](./02_basics/06_Function.md) · [Data locations](./02_basics/07_Data_Location.md) · [Arrays and structs](./02_basics/08_Array_Struct.md) · [Mappings](./02_basics/09_Mapping.md) · [Constants and errors](./02_basics/10_Constants_Errors.md) |
| 3. Contract development | 11–16 | [Inheritance, interfaces and libraries](./03_core/11_Inheritance_Interface_Library.md) · [Modifiers](./03_core/12_Modifier.md) · [Events](./03_core/13_Event.md) · [ETH and fallback](./03_core/14_Eth_Fallback.md) · [Call and delegatecall](./03_core/15_Call_Delegatecall.md) · [ABI and selectors](./03_core/16_ABI_Selector.md) |
| 4. Advanced mechanics and safety | 17–20 | [CREATE and CREATE2](./04_advanced/17_Create_Create2.md) · [SELFDESTRUCT](./04_advanced/18_Delete_Contract.md) · [Try/catch](./04_advanced/19_TryCatch.md) · [Security fundamentals](./04_advanced/20_Security_Risks.md) |
| 5. Mini-projects | 21–23 | [Counter](./05_projects/21_Project_Counter.md) · [SimpleBank](./05_projects/22_Project_SimpleBank.md) · [Voting](./05_projects/23_Project_Voting.md) |
| 6. Token standards and NFTs | 24–27 | [ERC20](./06_standards/24_ERC20.md) · [ERC721](./06_standards/25_ERC721.md) · [ERC1155](./06_standards/26_ERC1155.md) · [WETH](./06_standards/27_WETH.md) |
| 7. Distribution and governance | 28–33 | [Faucet](./07_distribution/28_Faucet.md) · [Merkle airdrop](./07_distribution/29_Airdrop.md) · [Payment splitting](./07_distribution/30_PaymentSplit.md) · [Token vesting](./07_distribution/31_TokenVesting.md) · [Token locker](./07_distribution/32_TokenLocker.md) · [Timelock and Governor](./07_distribution/33_Timelock.md) |
| 8. Off-chain authorization and batching | 34–38 | [Merkle proofs](./08_offchain_auth/34_MerkleTree.md) · [ECDSA signatures](./08_offchain_auth/35_Signature.md) · [EIP-712](./08_offchain_auth/36_EIP712.md) · [ERC20 Permit](./08_offchain_auth/37_ERC20Permit.md) · [Multicall](./08_offchain_auth/38_MultiCall.md) |
| 9. Markets and DeFi | 39–43 | [Dutch auction](./09_protocols/39_DutchAuction.md) · [NFT swap](./09_protocols/40_NFTSwap.md) · [ERC4626 vault](./09_protocols/41_ERC4626.md) · [DEX](./09_protocols/42_DEX.md) · [Flashloan](./09_protocols/43_Flashloan.md) |
| 10. Upgrades and multisig | 44–48 | [Proxy basics](./10_upgrade_governance/44_ProxyContract.md) · [Upgrades](./10_upgrade_governance/45_Upgrade.md) · [Transparent proxy](./10_upgrade_governance/46_TransparentProxy.md) · [UUPS](./10_upgrade_governance/47_UUPS.md) · [Multisig](./10_upgrade_governance/48_MultisigWallet.md) |
| 11. Randomness and cross-chain | 49–50 | [Randomness and Chainlink VRF](./11_external_systems/49_Random.md) · [Cross-chain bridge](./11_external_systems/50_CrossChainBridge.md) |
