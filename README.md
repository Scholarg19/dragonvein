# 龙脉矿场 DragonVein

Idle on-chain mining on **BNB Chain** (**BNB Smart Chain**, **BSC**) for Binance Agent ID holders.

Claim a free miner, and it produces **VEIN** — non-transferable on-chain points — over time. Come back to claim before its storage fills up; consecutive-day claims build a streak bonus of up to +25%.

## Live on BNB Smart Chain (BSC)

- Website: https://dragonvein.opav.work
- Contract (BSC mainnet): `0x6BACB973849de42a03418598C3E7b18396976eCD`
- Source verification: Sourcify (exact match)
- Chain: BNB Chain / BNB Smart Chain (BSC, chain id 56)

## How it works

- **Prospector (free)** — 10 VEIN/day, storage cap 20 VEIN. Requires the claiming address to hold a Binance Agent ID (checked on-chain against the Agent ID registry on BSC). One per wallet, soulbound.
- **Core (0.001 BNB)** — 30 VEIN/day, cap 90. **Pro (0.003 BNB)** — 100 VEIN/day, cap 300. Paid tiers are game items; both are **disabled in Stage 1**.
- Claiming is account-wide: one transaction settles every miner you own.
- A weekly BNB reward pool exists in the contract but is **disabled in Stage 1**. Stage 2 opens only after a public trigger: 300 free miners claimed AND a 40% weekly claim rate.

## Stage 1 — Points Season

The contract currently accepts no BNB at all: paid miners OFF, reward pool OFF. VEIN is a non-transferable points balance recorded in the contract. It cannot be sold or transferred, and no value is promised for it.

## For agents

The site ships an `llms.txt` interface so agent wallets can read status and operate the contract directly: https://dragonvein.opav.work/llms.txt

## Repository contents

This repository hosts the static website (GitHub Pages). The DragonVein contract is a single verified Solidity contract deployed on BNB Smart Chain (BSC); see the contract address above for the on-chain source.
