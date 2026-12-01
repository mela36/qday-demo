# Hybrid Inspector (TypeScript, React + QoreX)

Shows what a QoreChain hybrid signature looks like, on the testnet `qorechain-diana`.

1. **Connect QoreX** (`window.qorex.native`): address, balance, ML-DSA-87 key status.
2. **Send** QOR with a memo through `qorexSignAndBroadcast` (`@qorechain/qorex-types`):
   QoreX signs with secp256k1 and ML-DSA-87 and broadcasts.
3. **Verify** any diana transaction hash: the classical signature (64 bytes), the
   ML-DSA-87 signature (4,627 bytes, FIPS 204) in the `PQCHybridSignature` extension,
   and the chain's own verdict, the `pqc_hybrid_verify` event. Links to the explorer.

```sh
pnpm dev     # http://localhost:5173  (add ?tx=<HASH> to open a transaction directly)
```

The REST calls go through the Vite proxy `/lcd` -> `https://api-testnet.qore.host`,
because the public REST endpoint sends no CORS headers. Testnet only.

## qday-demo: what this app proves for our submission

This copy is part of the [qday-demo](https://github.com/mela36/qday-demo) Build
Before Q-Day (Quantum Pass) submission. Source: the Workshop 1 example
`03-hybrid-inspector` in
[qorechain/build-before-qday](https://github.com/qorechain/build-before-qday)
(Apache-2.0, see that repo's LICENSE); the only change is the pre-filled
transaction below.

- **Counter contract (deployed on testnet, chain 9800):**
  `0x29039aF6B633f8Cd3050f03De8568161D72059Ad`
- **Hybrid-signed transaction, verified on chain:** the verify box opens with
  `DD89AFBB531F944E60B0944013EDC81E8DC29DF64DCC3680968989EB3831C20E`
  (EVM authorisation window, 600 blocks / 5 txs) — classical secp256k1 +
  ML-DSA-87, `pqc_hybrid_verify` event with status `verified`.
- **QoreX proof address (registration):**
  `qor1k6pzfjkph6m3ztaklrfwj35zcsx9gs0gdztzf7`
  (EVM `0xb68224cac1beb7112fb6f8d2e94682c40c5441e8`).
- **Deployer / hybrid tx sender:**
  `qor1fwamt6095xjcs2lnnv5dwjssvvtfwtk0pgyssr`
  (EVM `0x4BBbb5e9e5A1A5882Bf39B28d74a106316972ecf`).

Open the app and press Inspect to see the chain's verdict, or connect QoreX
and send a hybrid transaction of your own.
