# idena.social-mod

Content moderation smart contract for idena.social.

It's an on-chain record of moderation decisions: which addresses and which transactions are banned, and who the moderators are. Users can also report addresses and transactions to the moderators. It doesn't hide anything itself; the idena.social UI reads it and decides what to show. It has no owner or admin: everything is governed by stake and vouches.

Smart Contract is live: https://scan.idena.io/contract/0x5e0B5e205114786777887ac9925f290a28927238

## Who can do what

There are two kinds of moderator:

- **Stakers:** any identity with at least 1,000,000 iDNA staked. The contract checks stake on a staker's first action in an epoch and trusts the result for the rest of that epoch (see [Asynchronous checks](#asynchronous-checks)), so this updates on its own as stakes change.
- **Vouched moderators:** any address that at least one staker has vouched for.

| Action | Staker | Vouched moderator |
| --- | --- | --- |
| Ban an address (for a number of epochs or permanently, optional reason) | ✓ | ✓ |
| Unban an address (optional reason) | ✓ | ✓ |
| Ban or unban a single transaction (bans last until lifted; optional reason either way) | ✓ | ✓ |
| Ban up to 100 transactions at once, with one reason (e.g. to clean up a banned account's posts) | ✓ | ✓ |
| Vouch for an address (at most 5 vouches in effect at a time) | ✓ | — |
| Revoke every vouch for an address | ✓ | — |
| Withdraw a vouch you made | ✓ (even if banned or no longer a staker) | — |

Anyone who isn't banned, moderator or not, can **report** an address or a transaction, with a reason.

## Rules

- **Moderators can't be banned.** Stakers never can be. A vouched moderator first has to have their vouches revoked by a staker, which turns them into an ordinary address.
- **Banned addresses can't moderate.** They can't ban or unban (addresses or transactions), vouch or revoke, and can't be vouched for. They can still withdraw vouches they made.
- **Transaction bans cover any transaction** (a post, reply, message or any other idena.social action), including a moderator's, because the contract can't see who sent a transaction. Only that piece of content is affected, not the sender.
- **Address bans expire by themselves** at their end epoch. Banning an already-banned address replaces the old ban, and keeps the time the ban started if the old one was still in effect.
- **Reports are only events.** Nothing is stored but the block they're in (`r:`), so the contract doesn't count or deduplicate them; they're read from the `report` and `reportTransaction` events. A report doesn't ban anything by itself.
- **Stake is confirmed once per epoch.** Once an identity lookup has found 1M+ stake, the address counts as a staker until the epoch ends. Stake can still drop mid-epoch if the identity is killed; it then keeps a staker's powers until the next epoch. A failed check isn't remembered, so stake added mid-epoch counts from the next action.
- **Vouches persist** if the voucher's stake later drops. Withdrawing a vouch, or a staker revoking it, frees the voucher's slot.
- **Guards:** you can't ban, vouch for or report yourself, and reasons are capped at 280 UTF-8 bytes.
- **Send 0 iDNA.** The contract never reads the amount sent with a call: idena-go gives a call that sends nothing a nil amount, and reading it fails the call on mainnet (the contract runner doesn't reproduce this). iDNA sent anyway stays in the contract, which can't pay it out.

## Methods

Each method takes one JSON string argument, like the idena.social contract. `address` accepts any case, with or without `0x`.

| Method | Argument | Who can call |
| --- | --- | --- |
| `ban` | `{ address, epochs?, reason? }` | Moderators. `epochs` is how many epochs the ban lasts (1 ends it at the next epoch); omit it or pass 0 for a permanent ban. |
| `unban` | `{ address, reason? }` | Moderators. The reason is only recorded in the `unban` event, since the ban record is deleted. |
| `banTransaction` | `{ hash, reason? }` | Moderators. `hash` is the transaction hash, in any case, with or without `0x`. The reason is only recorded in the `banTransaction` event. |
| `banTransactions` | `{ hashes, reason? }` | Moderators. Bans up to 100 transactions in one call, all with the same reason. Hashes already banned (or repeated) are skipped, so a list can be sent again as is; one malformed hash fails the whole call. |
| `unbanTransaction` | `{ hash, reason? }` | Moderators. The reason is only recorded in the `unbanTransaction` event. |
| `vouch` | `{ address }` | Stakers. |
| `withdrawVouch` | `{ address }` | Whoever made the vouch. |
| `revokeVouches` | `{ address }` | Stakers. |
| `report` | `{ address, reason }` | Anyone who isn't banned. The reason is required. |
| `reportTransaction` | `{ hash, reason }` | Anyone who isn't banned. The reason is required. |

### Asynchronous checks

Stake can only be read through an identity lookup promise, so a check that depends on stake runs in a callback. A callback that rejects the action does **not** fail the transaction: the receipt still says `success: true`. To confirm an action took effect, look for its event; the rejection reason is in `actionResult.subActionResults[].error`.

A staker is only looked up on their first action in an epoch. A lookup that finds 1M+ stake records the epoch in `s:`, and for the rest of that epoch the staker's actions skip the lookup and run inside the call itself, like a vouched moderator's. A rejected action then fails the transaction as usual.

`ban` looks up the target to make sure it isn't a staker. This can't be skipped, since only confirmed stakers are recorded and an address that wasn't one may have staked since. A target already confirmed this epoch is rejected outright. `ban` then looks up the caller too, unless they're a vouched moderator or a staker confirmed this epoch. `unban`, `banTransaction`, `banTransactions` and `unbanTransaction` look up the caller on the same condition. `vouch` and `revokeVouches` look up the caller unless they're a staker confirmed this epoch.

The callbacks (the methods starting with `_`) can't be called directly: the VM refuses `_` methods outside a callback, and `@privateMethod` also checks that the caller is the contract itself.

Each callback gets `_gasLimit` wasm gas, which defaults to 4,000,000 and can be set in the argument. That covers every callback with room to spare, with one exception: vouching for or revoking an address costs about 60,000 more for each voucher it already has. The default works up to roughly 50 existing vouchers for `vouch` and 65 for `revokeVouches`; beyond that, pass a higher `_gasLimit`.

`banTransactions` sizes its callback gas automatically: 4,000,000 plus 1,100,000 per transaction, unless `_gasLimit` is set. A banned transaction costs from about 430,000 wasm gas with no reason to about 720,000 with a maximum-length one, which goes in every `banTransaction` event (it isn't stored). A full batch of 100 with long reasons uses about 72M wasm gas, roughly a seventh of a block. A batch that needs no lookup (from a vouched moderator, or a staker confirmed this epoch) runs inside the call itself, so it simply needs a `maxFee` that covers it.

Only gas actually used is charged, but the transaction's `maxFee` has to cover the reservation: up to `2 × _gasLimit` for `ban`, and about 114M wasm gas for a full `banTransactions` batch from a staker who hasn't been confirmed this epoch. A call that makes no lookup reserves nothing.

## Reading state

Read state with `contract_readMap(contract, map, key, format)`. Keys use lowercase `0x` addresses (or transaction hashes), encoded as UTF-8 and hex-encoded for the RPC call.

| Map | Key | Format | Value |
| --- | --- | --- | --- |
| `b:` | address | `string` | Ban, as JSON: `{ moderator, epoch, permanent, endEpoch, reason, since, bannedAt }`. The ban is active while `permanent` is true or the current epoch is below `endEpoch`. `since` and `bannedAt` are block timestamps in unix seconds: `bannedAt` is when this ban was made, and `since` when the current uninterrupted ban started (a ban that replaced one still in effect keeps the earlier `since`). So a client reading only this record can tell which of the address's content was made during the ban. |
| `t:` | transaction hash | `string` | Transaction ban, as JSON: `{ moderator, epoch }`. The transaction is banned while this exists. Its reason is only in the `banTransaction` event: storing it with every banned transaction made bans cost far more, and the map larger for clients that read it whole. |
| `m:` | address | `hex` | **Who vouched for the address**, as an address list. The address is a vouched moderator while the list is non-empty; it's removed once empty. |
| `v:` | voucher | `hex` | The addresses a staker has vouched for, as an address list. After a revocation an address can linger here until the list next changes; it only counts while `m:<that address>` still lists the staker. |
| `p:` | `<address>:<voucher>` | `hex` | `0x01` while that vouch is in effect. The contract uses it to check vouches without reading whole lists. |
| `s:` | address | `hex` | The epoch (u16, little-endian) in which an identity lookup last found the address with 1M+ stake. While it's the current epoch, the address acts as a staker without a lookup. |
| `h:` | block number, as 12 zero-padded decimal digits | `hex` | `0x01` for every block in which the contract emitted an event other than a report. See [Reading history](#reading-history). |
| `r:` | block number, as 12 zero-padded decimal digits | `hex` | `0x01` for every block in which the contract emitted a report event. |

To list a whole map, use `contract_iterateMap(contract, map, continuationToken, keyFormat, valueFormat, limit)`, with `keyFormat` `string`: the keys come back without the map prefix, and a `continuationToken` of `0x` means there are no more. This reads the current bans (`b:`, `t:`) and vouched moderators (`m:`) without any history.

An address list is 20-byte addresses back to back, so split the hex after `0x` into 40-character chunks. Lists are stored as bytes rather than JSON because the chain charges for every byte read and written.

`s:` only records stakers who have acted, so it isn't a list of stakers. Check an address's stake with the `dna_identity` RPC.

The `@view` methods (`isBanned`, `isTransactionBanned`, `vouchCount`, `hasVouched`) are for other contracts to call through `createCallFunctionPromise`. The node's `contract_readonlyCall` only supports built-in contracts.

## Events

The maps above only hold the current state. Events give the full history, including who lifted a ban and why, bans that were later replaced, and reports.

Addresses are 20 bytes, numbers are little-endian, booleans are 1 byte and text is UTF-8.

| Event | Args |
| --- | --- |
| `ban` | address, moderator, epoch (u16), permanent (bool), endEpoch (u32), reason |
| `unban` | address, moderator, reason |
| `banTransaction` | transaction hash (32 bytes), moderator, epoch (u16), reason. `banTransactions` emits one per transaction it bans. |
| `unbanTransaction` | transaction hash (32 bytes), moderator, reason |
| `vouch` / `vouchWithdrawn` | address, voucher, vouch count (u32) |
| `vouchesRevoked` | address, staker, vouches revoked (u32) |
| `report` | address, reporter, reason |
| `reportTransaction` | transaction hash (32 bytes), reporter, reason |

### Reading history

A node can't list a contract's transactions, so the contract records the blocks its events are in. Every block in which it emits an event gets an entry, written once per call or callback, so a batch adds one: in `r:` for reports, in `h:` for everything else. Reports are cheap and anyone can send them, so a client that only needs bans and moderators reads `h:` and never reads a report. To read the history with nothing but a node:

1. List `h:` (and `r:`, for reports) with `contract_iterateMap(contract, 'h:', continuationToken, 'string', 'hex', limit)`. The keys are block numbers, zero-padded so that they come back in block order. To resume from a block you've already read, pass as `continuationToken` the hex of the UTF-8 key `h:` followed by the next block number, padded to 12 digits.
2. For each block, get its transactions with `bcn_blockAt` and their receipts with `bcn_txReceipt`, and keep the successful ones whose `contract` is this one. Their `events` are this contract's events, in order, and the block's `timestamp` is when they happened. A block can be in both indexes: take reports from the blocks listed in `r:` and everything else from those in `h:`, so nothing is counted twice.

A client doesn't need the whole history to know what's banned: the maps hold the current state, including when each address ban started. It can read them once, then follow only the `h:` entries after the block it read them at.

A call refused in a callback emits no event and records no block. Recording a block costs about 340 gas.

## Limits

- **No owner, pause or upgrade.** Moving to a new contract means deploying it and migrating the bans across. The new contract can read each ban directly from this one's storage, so the migration needs no trust.
- **History is stored as an index, not in full.** Unbans, replaced bans, reports and transaction bans' reasons only survive in events; `h:` and `r:` record which blocks hold them.

## Build

```
yarn install
yarn asbuild:release   # build/release/idena.social-mod.wasm
```

The build uses `asb`, which bundles the AssemblyScript compiler version the idena SDK transforms are written for. Running `asc` 0.27 directly fails on current Node versions.

## Test

The tests run against [idena-contract-runner](https://github.com/idena-network/idena-contract-runner) on `localhost:3333`:

```
yarn test   # builds both targets, then runs jest
```

The runner can't give identities stake, so `yarn asbuild:test` also produces `build/test/idena.social-mod.wasm`. In that build the stake threshold is 0, which makes every address a staker. Tests that need stakers run against it; everything else runs against the release build. The test build is for testing only; never deploy it.

## License

[MIT](LICENSE)
