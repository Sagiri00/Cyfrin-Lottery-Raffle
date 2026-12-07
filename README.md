# Proveably Random Raffle Contracts

## About

A provably random smart contract lottery built with **Foundry**, **Chainlink VRF v2.5**, and **Chainlink Automation**. Players enter by paying an entrance fee, and after a set time interval when conditions are met, Chainlink Automation triggers a VRF randomness request to select a winner on-chain.

## What It Does

1. **Ticket Entry & Prize Pool:** Users enter the raffle by paying an entrance fee, which accumulates into the prize pool for the winner.
2. **Automated Draw Conditions (`checkUpkeep`):** Checks whether enough time has passed, the raffle is open, there are players with ETH in the pool, and the VRF subscription is funded.
3. **Chainlink VRF v2.5 Randomness:** Requests provably random words and picks a winner in `fulfillRandomWords` using modulo selection over active players.
4. **Chainlink Automation (`performUpkeep`):** Programmatically triggers winner selection once upkeep conditions are met.

## Setup & Usage

### Build & Unit Test (Local)

```bash
forge build
forge test
```
---

### Updated `ProblemsIFaced`

```text
// 1. Creating & funding Chainlink VRF v2.5 subscriptions programmatically:
//    Generating subscription IDs in code, passing IDs/signers consistently across scripts,
//    and funding subscriptions with LINK via transferAndCall took extra debugging—especially
//    when running against a forked testnet without enough LINK balance.

// 2. Local Anvil block state & 0x11 underflow panic:
//    Calling createSubscription() on a fresh Anvil instance at block 0 triggered an arithmetic
//    underflow (0x11) on block.number - 1 until a block was mined (evm_mine / vm.roll).

// 3. Writing & broadcasting Foundry scripts:
//    Structuring DeployRaffle and Interactions scripts, passing explicit --private-key / --sender
//    with --broadcast, and tracing reverts with cast run, cast call, and cast receipt took time
//    to piece together.

// 4. Environment & CLI flags:
//    Making sure PRIVATE_KEY in .env included the 0x hex prefix and passing required arguments
//    such as --report <FORMAT> to forge coverage.
