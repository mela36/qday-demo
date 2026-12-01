# qday-demo — Build Before Q-Day (Quantum Pass)

Submission for the [Build Before Q-Day](https://build.qorechain.io) developer fest, Quantum Pass level (Workshop 1): one hybrid-signed transaction, verified on chain.

## On-chain proof (QoreChain testnet `qorechain-diana`, EVM chain ID 9800)

- Account: `0x4BBbb5e9e5A1A5882Bf39B28d74a106316972ecf` (`qor1fwamt6095xjcs2lnnv5dwjssvvtfwtk0pgyssr`)
- Counter contract: `0x29039aF6B633f8Cd3050f03De8568161D72059Ad`
- PQC key registration tx: `5FB1011CF631C560A02F4F76850F376F7B2F1B1D478AC1BE6E4CE195D864CB2D`
- Hybrid-signed window-open tx: `DD89AFBB531F944E60B0944013EDC81E8DC29DF64DCC3680968989EB3831C20E`
- Verification: `pqc_hybrid_verify` event, `status: verified`, algorithm `dilithium5` (ML-DSA-87)

Verify it yourself:

```sh
curl -s https://api-testnet.qore.host/cosmos/tx/v1beta1/txs/DD89AFBB531F944E60B0944013EDC81E8DC29DF64DCC3680968989EB3831C20E
```

What this shows: the transaction carries both a classical secp256k1 signature and a post-quantum ML-DSA-87 signature, and the validators verified both.

## Try it in the browser: Hybrid Inspector

`apps/hybrid-inspector/` is a React app (Workshop 1 example `03-hybrid-inspector`, Apache-2.0) that connects QoreX, sends a hybrid-signed QOR transaction with a memo, and verifies any diana transaction hash on chain. It opens with our verified hybrid transaction above pre-filled. Run it with `cd apps/hybrid-inspector && pnpm install && pnpm dev` (needs QoreX to connect; the verify box works without a wallet).

# QoreChain Hardhat starter

A [Hardhat 3](https://hardhat.org) project for the QoreChain EVM, using the
viem toolbox: a `Counter` contract, tests on Hardhat's simulated network, an
Ignition deploy module, and a small helper that opens the EVM authorisation
window your deployer needs.

| Network | EVM chain id | Hardhat network | RPC |
| --- | --- | --- | --- |
| Testnet (`qorechain-diana`) | 9800 | `qorechainTestnet` | `https://evm-testnet.qore.host` |
| Mainnet (`qorechain-vladi`) | 9801 | `qorechain` | `https://evm.qore.host` |

## Prerequisites

- Node.js 22 or later (Hardhat 3 requires it).
- A funded account on the network you deploy to.

## Setup

```sh
pnpm install
cp .env.example .env   # the scaffolder already did this
```

Put the deployer's key in `.env` (`PRIVATE_KEY`), or store it encrypted with
`npx hardhat keystore set PRIVATE_KEY`. Never commit `.env`.

## Build and test

```sh
pnpm build    # hardhat build
pnpm test     # hardhat test, on the simulated network
```

## Before you deploy: open an EVM window

QoreChain admits an EVM transaction only when the sender has:

1. a registered **ML-DSA-87** key, and
2. a live **EVM authorisation window**.

Both are set up on QoreChain's native lane with messages signed with the
post-quantum key, so the secp256k1 key in `PRIVATE_KEY` can never authorise
spending on its own. A deploy from an account without them is refused, so do
this first:

```sh
pnpm window status     # account, PQC key, window
pnpm window register   # once per account: registers its ML-DSA-87 key
pnpm window open       # opens a window: 600 blocks, 5 transactions
```

With `QORE_MNEMONIC` set, the helper derives the account and its ML-DSA-87 key
from the mnemonic. Otherwise it uses `PRIVATE_KEY` for the account and a PQC
recovery code, `QORE_PQC_RECOVERY_CODE`, for the ML-DSA-87 key; it stops with a
message if the code is missing. Create a code once and put it in `.env`:

```sh
pnpm window recovery-code   # prints a new QRC1 code (generatePqcRecoveryCode)
```

Keep a copy of the code apart from the private key and keep using the same
one: a different code gives the account a different ML-DSA-87 key. If the
account already has a key registered by another wallet, open the window from
that wallet instead. An account registered with this helper before SDK 0.13.0
has a different key registered; `pnpm window status` then shows
"registered, but NOT this key". Rotate it to the recovery-code key with
`rotatePqcKeyMsg` (MsgRotatePQCKey), loading the old key with
`unifiedAccountFromSeed(seed, { legacySeedDerivation: true })` (see the
`@qorechain/sdk` README).

- The window bounds blocks, EVM transactions, and the total they may spend:
  value **plus** the maximum fee (gas limit x fee cap) of each transaction.
  `pnpm window open` sizes it for transactions of up to 3,000,000 gas at a
  250 gwei fee cap; set `QORE_WINDOW_MAX_UQOR` to choose the total yourself.
- `blocks` is a block count, not a duration.
- Opening a window **advances the account's nonce**. Open it first, then
  deploy. Hardhat Ignition waits for 5 confirmations of the account's last
  transaction, so give the window about 10 seconds to settle before
  `pnpm deploy:testnet`; otherwise it stops with HHE10402 and you run it again.
- Opening replaces any earlier window.

## Deploy

```sh
pnpm window open
pnpm deploy:testnet
# = hardhat ignition deploy ignition/modules/Counter.ts --network qorechainTestnet
```

Pass `--parameters` to Ignition to change the initial count.

Contract verification: Sourcify does not list chain ids 9800 and 9801 yet.

## Project layout

```
contracts/Counter.sol          the contract
test/Counter.ts                tests (node:test + viem)
ignition/modules/Counter.ts    the deploy module
scripts/window.ts              the EVM window helper (pnpm window)
hardhat.config.ts              compiler settings and the QoreChain networks
```
