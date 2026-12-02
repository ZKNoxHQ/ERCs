---
title: Derivation Path for EIP-7702 Accounts
description: One BIP-44 rooted HD path for EIP-7702 delegated EOAs, split by protocol, account, purpose, chain and address index.
author: Renaud Dubois (@rdubois-crypto), Paul (@0xpaulio), zy0n (@zy0n), Simon Masson (@simonmasson)
discussions-to: <ethereum-magicians thread URL>
status: Draft
type: Standards Track
category: ERC
created: 2026-11-26
requires: 155, 7702
---

## Abstract

This ERC defines a single hierarchical deterministic derivation path for the secp256k1 keys of externally owned accounts (EOAs) that delegate their code with [EIP-7702](./eip-7702.md):

```
m/44'/60'/N'/d'/a'/p'/k/w
```

where `N` is the number of this ERC. The first three levels are fixed. The next five select a protocol `d`, an account `a`, a purpose `p`, a chain `k` and an address index `w`. The ERC also defines a registry of purpose values, a list of protocol identifiers, rules for allocating address indexes and an account discovery procedure.

## Motivation

EIP-7702 lets an EOA install a delegation designator so that the account executes the code of a delegate contract. The account keeps its address and its private key. Wallets that create such accounts currently pick their own derivation paths, so a seed restored in another wallet shows different addresses and the funds appear to be missing.

Users also spread their activity over several addresses with different risk and privacy profiles: one address that executes DeFi operations completing in a single transaction, one that holds positions over time, deposit addresses given to third parties, one that pays gas. Each wallet invents its own layout for this.

Privacy protocols execute calls from fresh addresses after a withdrawal. Several applications serving different protocols can share one seed, and they must not hand out the same address. An address that is the same on every chain also links the activity of its owner across chains.

Hardware signers bind an application to a set of derivation path prefixes. A layout whose fixed part comes first allows a dedicated application to be restricted to its subtree, or to the subtree of one protocol.

This ERC addresses these points with the following requirements:

1. There is exactly one path, so that importing a seed or migrating between wallets yields the same accounts.
2. The path is rooted at `m/44'/60'`, the Ethereum coin type, so that existing Ethereum tooling can derive the keys.
3. The levels an application varies come after the levels fixed for it, so that hardware signers can lock an application to `m/44'/60'/N'` or to the subtree of one protocol.
4. Keys of different protocols are separated, so that applications sharing a seed do not collide.
5. Each address is bound to one chain, so that activity on different chains is not linked by address and a wallet only needs to watch that chain to know whether the address was used.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 and RFC 8174.

### Path

Keys are derived with [BIP-32](https://github.com/bitcoin/bips/blob/9f3d3bc6a60db16efbdc71ac8f7ea30217fc0c39/bip-0032.mediawiki) over secp256k1, from a master key typically obtained from a [BIP-39](https://github.com/bitcoin/bips/blob/9f3d3bc6a60db16efbdc71ac8f7ea30217fc0c39/bip-0039.mediawiki) seed, along the path:

```
m / 44' / 60' / N' / d' / a' / p' / k / w
```

| Level | Name | Hardened | Value |
|-------|------|----------|-------|
| 1 | BIP-43 purpose | yes | `44'`, as in [BIP-44](https://github.com/bitcoin/bips/blob/9f3d3bc6a60db16efbdc71ac8f7ea30217fc0c39/bip-0044.mediawiki) |
| 2 | Coin type | yes | `60'`, Ether in SLIP-0044 |
| 3 | ERC number | yes | `N'`, the number of this ERC |
| 4 | Protocol `d` | yes | `0` or a protocol identifier, `0 <= d < 2^31` |
| 5 | Account `a` | yes | `0 <= a < 2^31` |
| 6 | Purpose `p` | yes | a value from the purpose registry, `0 <= p < 2^31` |
| 7 | Chain `k` | no | a chain ID, `1 <= k < 2^31` |
| 8 | Address index `w` | no | `0 <= w < 2^31` |

The Ethereum address of the account is the address of the public key at the leaf of this path. A wallet conforming to this ERC MUST derive the keys of the persistent EIP-7702 accounts it creates at this path and MUST NOT use any other path for them.

Single-use senders that a protocol derives in its own subtree are out of scope, for example a sender derived from a privacy pool note and used for a single withdrawal.

Level 3 holds the number of this ERC, hardened, as [BIP-43](https://github.com/bitcoin/bips/blob/9f3d3bc6a60db16efbdc71ac8f7ea30217fc0c39/bip-0043.mediawiki) does for BIPs. In this document `N` denotes that number.

### Protocol

`d = 0` designates accounts that do not act for a specific protocol. An application acting for a privacy protocol MUST derive the keys it uses for that protocol under the identifier of that protocol. The identifier of a protocol is the index its own key derivation already uses to name it, without the hardened bit.

The following identifiers are known at the time of writing. This list is informative. A protocol whose key derivation has no such index picks a nonzero value that does not appear in it.

| Protocol | `d` | Index it already uses |
|----------|-----|-----------------------|
| Railgun | `1984` | Coin type of its key derivation, `m/44'/1984'/...` and `m/420'/1984'/...` |
| Tornado Cash | `29795` | Purpose of the Tornado Cash derivation in the Kohaku SDK, `m/29795'/1'/...` |
| Privacy Pools | `28784` | Purpose of the Privacy Pools derivation in the Kohaku SDK, `m/28784'/1'/...` |

### Purpose registry

| `p` | Name | Use |
|-----|------|-----|
| 0 | Atomic DeFi | Addresses executing DeFi operations whose effects complete within one transaction, such as a batched approval and swap, or an exit from a privacy protocol followed by calls in the same transaction. Funds are not expected to remain on the address between transactions. |
| 1 | Non-atomic DeFi | Addresses holding DeFi positions across transactions, such as lending, liquidity provision, staking, or orders settled later. |
| 2 | Payment | Addresses given to a person or a service to receive funds, such as a deposit address whose incoming funds are then forwarded or shielded. |
| 3 | Gas | Addresses paying transaction fees, or funding other addresses of the same seed for transaction fees. |

An address executing calls after an exit from a privacy protocol MUST be derived with the identifier of that protocol as `d` and with `p = 0`. Wallets MUST use a new address index `w` for each such exit and MUST NOT give these addresses out to receive funds.

Values from `4` to `65535` are reserved for future ERCs. Wallets MUST NOT derive keys at a reserved value. Values from `65536` to `2^31 - 1` are for private use; their meaning is wallet specific and not interoperable.

### Chain

`k` is the chain ID, as defined in [EIP-155](./eip-155.md), of the chain on which the address is used. `k` MUST NOT be `0`. A chain whose ID is greater than or equal to `2^31` cannot be represented and is out of scope of this ERC.

An address can still receive funds on another chain, for instance from a bridge or by mistake. Wallets SHOULD watch their addresses on every chain they support. A key MAY sign a transaction or an EIP-7702 authorization for a chain other than `k` after the user has been warned and has explicitly confirmed. A key MUST NOT sign an EIP-7702 authorization whose chain ID is `0`.

### Address index

`w` starts at `0` and is incremented sequentially within each `(d, a, p, k)` branch. A wallet allocating a new index:

- MUST reserve and persist the index before signing anything with its key;
- MUST NOT reuse an index whose key has signed anything, including an operation that was abandoned or failed;
- SHOULD check that the candidate address has a zero nonce and no code on chain `k` before using it;
- SHOULD NOT leave more than 20 consecutive reserved and unused indexes in a branch.

### Account discovery

A wallet restoring a seed SHOULD discover accounts as follows, for `d = 0` and for each protocol identifier it supports:

1. Set `a = 0`.
2. For each registered purpose `p` and each chain ID `k` the wallet supports, derive addresses for `w = 0, 1, 2, ...` on chain `k` and stop after 20 consecutive unused addresses.
3. If at least one address of account `a` is used, increment `a` and go to step 2. Otherwise stop.

An address is used if it has a nonzero nonce, a nonzero balance, nonempty code (including a delegation designator `0xef0100 || address`), or any other activity the wallet tracks. A payment address may have forwarded everything it received, so wallets SHOULD also count past incoming transfers as use for purpose `2`. Wallets SHOULD also look for funds held by discovered addresses on the other chains they support.

## Rationale

**Single path.** Any conforming wallet restoring the same seed finds the same accounts, without asking the user to choose among candidate paths.

**Root at `m/44'/60'`.** Keys in this subtree are ordinary Ethereum keys. Wallets and hardware applications already allowed on `m/44'/60'` can derive them, which makes import and migration possible without a dedicated application.

**Fixed levels first.** Hardware signers declare the paths an application may use as prefixes and do not support a wildcard in the middle of a path. An earlier version of this layout, `m/44'/60'/a'/N'/p'/c/w`, could not be locked to a subtree. Placing the ERC number at level 3 makes `m/44'/60'/N'` a usable prefix, and placing the protocol at level 4 makes `m/44'/60'/N'/d'` a usable prefix for an application dedicated to one protocol.

**ERC number at level 3.** As in BIP-43, the index names the specification that defines the layout of the subtree. The keys below it are ordinary EOAs that may or may not delegate with EIP-7702, for instance a payment address that only receives, so the number of this ERC describes the subtree better than the number of EIP-7702. A later ERC defining another layout gets its own subtree.

**Protocol before account.** Several applications can share one seed, for instance a Railgun wallet and a wallet handling Tornado Cash, and each keeps its own index counters. Without a protocol level both would hand out the same address: one address would then execute exits from two protocols, which links them on chain, and each application could overwrite the delegation of the other. A hardened protocol level separates their keys for every purpose and lets a device or a host restrict an application to the subtree of its protocol. Encoding the protocol in the bits of the purpose, or in a non-hardened level, would not allow such a restriction. Reusing the index each protocol already uses in its own key derivation needs no new registry and keeps the value recognizable.

**Account before purpose.** An account groups every purpose of one user profile, in the same way as a BIP-44 account. Purposes are subdivisions of an account.

**Hardened `d'`, `a'` and `p'`.** Public data or a leaked private key from one `(d, a, p)` subtree gives no information about any other subtree.

**Chain level.** An address that is the same on every chain links the activity of its owner across chains, and a wallet that does not watch a chain cannot tell whether an address was used there. Binding each address to one chain solves both: a wallet allocating an index on chain `k` only needs to check chain `k`. A value meaning any chain would bring back collisions on chains a wallet does not watch, so `k = 0` is not allowed, and no key of this subtree signs an EIP-7702 authorization valid on every chain. Signing for another chain remains possible after a warning, because bridges usually deliver to the same address on the destination chain and funds can be sent on the wrong chain. Chain IDs of `2^31` or more do not fit in a non-hardened level; at the time of writing they concern a small number of chains, mostly test networks.

**Non-hardened `k` and `w` after `p'`.** The extended public key at depth 6 lets a service derive every address of one purpose, on every chain, without holding private keys, for instance a payment backend generating deposit addresses or a watch-only indexer. Placing the chain before the purpose would require one extended public key per chain. The cost of non-hardened levels is described in Security Considerations.

**No change level.** BIP-44 separates external and internal addresses with a change level. Here the purpose already tells whether an address is given out, so such a level would be redundant.

**Counter rules.** Reserving before signing prevents a crash or a timeout from handing the same index out twice. An abandoned operation may still have exposed a signed EIP-7702 authorization, for instance to a bundler during gas estimation, so its index is never reused.

**Single-use protocol senders out of scope.** A sender derived from protocol data and used once has no reason to be found by a generic wallet. Keeping it out of `m/44'/60'` prevents standard wallets from discovering it and showing it next to the public accounts of the same seed.

**Fresh executor per privacy exit.** Two exits executed from the same address are linked on chain. A new address per exit keeps them apart, and the executor stays recoverable by any conforming wallet if funds remain on it after a failed call.

**Purpose separation.** Separate keys per purpose allow separate delegations per purpose, limit what a leaked key or a faulty delegate exposes, and keep a payment address given to third parties from revealing the DeFi activity of the same user.

**Gap limit of 20.** This is the value used by BIP-44, which wallets already implement.

## Backwards Compatibility

This ERC defines a new path and changes no existing behavior.

The path does not collide with the layouts commonly used by Ethereum wallets: `m/44'/60'/0'/0/x`, `m/44'/60'/x'/0/0` and `m/44'/60'/0'/x`. The node `m/44'/60'/N'` coincides with account `N` of the layout `m/44'/60'/x'/0/0`, whose wallets derive `m/44'/60'/N'/0/0`. At depth 4 that layout uses the non-hardened index `0` while this ERC uses the hardened index `d'`, so the keys never coincide. An extended public key for `m/44'/60'/N'` only yields non-hardened children and reveals nothing about this subtree.

The path has 8 levels. Implementations limited to fewer levels cannot support this ERC. Some hardware signers only accept a fixed set of five-level path patterns for Ethereum signing and need an update to support it.

Accounts already created at other paths keep working. Moving them to this layout requires transferring assets and is out of scope.

## Test Cases

All vectors use the BIP-39 mnemonic below with an empty passphrase. Addresses are given with their mixed-case checksum.

```
abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about
```

BIP-39 seed:

```
5eb00bbddcf069084889a8ab9155568165f5c453ccb85e70811aaed6f6da5fc19a5ac40b389cd370d086206dec8aa6c43daea6690f20ad3d8d48b2d2ce9e38e4
```

As a sanity check, this seed gives `0x9858EfFD232B4033E47d90003D41EC34EcaEda94` at `m/44'/60'/0'/0/0`.

The vectors below use `N = 9999` as a placeholder. They will be regenerated with the number assigned to this ERC.

### Keys

| Path | Private key | Address |
|------|-------------|---------|
| `m/44'/60'/9999'/0'/0'/2'/8453/1` | `0x1f01ae56c141d1261f5ae9753231ec238894b5229cd866f04cc5072c6731ad8a` | `0x687285a413f2Bf0db7D20ab57EA9bD327c1372aE` |
| `m/44'/60'/9999'/0'/0'/3'/42161/0` | `0x8d4ab6b56ac4a804ad9b157bdae4004adca9a66d3d581d2cae91a32d359b5d0c` | `0xC7951F5f79dcbCdD48d9D696bE2319AC4C8b91B6` |
| `m/44'/60'/9999'/1984'/0'/0'/1/0` | `0x391caf2574c5b31940860f6fb1b3cd7c03f3a3c22a6c7daa1bb17120c18e1d0b` | `0xE0007d9Bde7948a48a1F195FAD9c0d2AF33B2ca9` |

### Derivation chain

Extended keys along `m/44'/60'/9999'/1984'/0'/0'/1/0`, the address executing calls after a Railgun exit on Ethereum mainnet, from level 3 to the leaf:

- Chain `m/44'/60'/9999'`
  - ext pub: `xpub6DCoCpSuQZJc6PZD4uAc46MoUSRKLBnWCXAqkgWwb4Zs5eMiu9fuAVEs1NwQVbNGQ8riPrxCPc9BhWJsttgy1ENZFMm2sqDCihNeDYc6oxC`
  - ext prv: `xprv9zDSoJv1aBkJsuUjxsdbgxR4vQapvj4eqJFExJ7L2j2tCr2aMcMecgvPA8xtom1JsXx8ASoXNyeQWx4mEjHGzkdCTCKRiMU3CZe6BTXsEiq`
- Chain `m/44'/60'/9999'/1984'`
  - ext pub: `xpub6FB8qjXQeb2XoKoCnCH9svX4CewGBh6Fd6nauqCU7GH7m2wxgG67abp2TwrPAcbVc2T3TE9NTnGoyzJLJpDRvZLcc9xRnYafgLWnW59JhnT`
  - ext prv: `xprvA2BnSDzWpDUEaqijgAk9WnaKed6mnENQFsrz7SnrYvk8tEcp8ims2oVYcfapzHYHsotYem8Rx2YyF9zGQMDMf9a4BiapTqFq4DpQKtYhseh`
- Chain `m/44'/60'/9999'/1984'/0'`
  - ext pub: `xpub6Ftz9qXmUj2NLgAXhPnrRvHVVjtjSmokQg5LPWeAwy2qGdcu2uzYeVH4uYYMjy81ytNEup1WQYfVBAMfgVwS6qcEpHwxFSstxFWLCPX5cnU`
  - ext prv: `xprvA2udkKzseMU58C64bNFr4nLkwi4F3K5u3T9jb8EZPdVrPqHkVNgJ6gxb4HevZ54TN5UgL5tFkShc34PF1yY8ThmYZLydniH1iujP5fmBYEz`
- Chain `m/44'/60'/9999'/1984'/0'/0'`
  - ext pub: `xpub6HgXh7C2KMcLQLTT3ZbZTDXEr5fxtFXwnJr8EFf1KMzV6oktEQopb6uqpxX6VggUu21zx6GPKikYJ7Cc8WbuUD3PJ4yzmjDrDmpBraNjhyH`
  - ext prv: `xprvA4hBHbf8Uz43BrNywY4Z65aWJ3qUUnp6R5vXRsFPm2TWE1RjgsVa3JbMyiHJKGr8xJsdVALVhsUbPnPJX6FMein4fimngipxTEe3S7xp85L`
- Chain `m/44'/60'/9999'/1984'/0'/0'/1`
  - ext pub: `xpub6LtVFcfy8jwNPwE3jEtwj9y5XnbtEQMM958GhdTQQHnQsrwuzZ4TcKtbEp3EH32Qigp5h79x6WFqXxAzLmDCbsPHKuZFL2EAdd7SM87Chvf`
  - ext prv: `xprvA7u8r795JNP5BT9adDMwN22LykmPpwdVmrCfuF3nqxFS14cmT1kD4Xa7PXLzftKc2SEp5ocPZ3js6o9YpHQj1UU24npe6fK55QtQhn5LRQU`
- Chain `m/44'/60'/9999'/1984'/0'/0'/1/0`
  - ext pub: `xpub6MctDwZD8SZayUGk4J65TqhMbiBnDg4Bz4ZDjp5Jv8sQ52T2k5UzuzPMLzgdavGDoMYogpuUTHr2f65gnj3K1cwnAdNUHTwfDTdj3mvbkum`
  - ext prv: `xprvA8dXpS2KJ51HkzCGxGZ56hkd3gMHpDLLcqdcwRfhMoLRCE7tCYAkNC4sVhBDv8hU6Bt72ZThkTd7NfsFRbnm2Rojjf9CGrgzMjZsAV2Jn9N`

### Watch-only derivation

The extended public key of `m/44'/60'/9999'/0'/0'/2'` is

```
xpub6K5sAobU79wsYJPcQ3o4A4NQhXdSMKqW5ZSDVGwmxasKJUupEzZoFiR42uKqAUjHfZYgkxs3avH3QMKfwPxhdVUJeJC4XUTNwmVqF2CQuui
```

and public derivation of `8453/1` from it gives `0x687285a413f2Bf0db7D20ab57EA9bD327c1372aE`, the address of `m/44'/60'/9999'/0'/0'/2'/8453/1` above.

### Non-conforming paths

Wallets MUST NOT derive keys at the following paths:

- `m/44'/60'/N'/0'/0'/0'/0/0`: `k` is `0`;
- `m/44'/60'/N'/0'/0'/4'/1/0`: `p` is a reserved purpose;
- `m/44'/60'/N'/0/0'/0'/1/0`: `d` is not hardened;
- `m/44'/60'/N'/0'/0'/0'/1'/0`: `k` is hardened.

### Chain rules

The key of `m/44'/60'/N'/1984'/0'/0'/1/0` MUST NOT sign an EIP-7702 authorization with chain ID `0`, MAY sign one with chain ID `42161` only after the user has been warned and has confirmed, and MAY sign one with chain ID `1`.

## Reference Implementation

```python
HARDENED = 0x80000000
ERC_NUMBER = None  # the number assigned to this ERC
RESERVED_PURPOSES = range(4, 0x10000)

# Informative list of known protocol identifiers.
PROTOCOLS = {"railgun": 1984, "tornado-cash": 29795, "privacy-pools": 28784}


def erc_number() -> int:
    if ERC_NUMBER is None:
        raise RuntimeError("ERC number not assigned")
    return ERC_NUMBER


def path_indices(d: int, a: int, p: int, k: int, w: int) -> tuple:
    for v in (d, a, p, k, w):
        if not 0 <= v < HARDENED:
            raise ValueError("index out of range")
    if k == 0:
        raise ValueError("k must be a chain ID")
    if p in RESERVED_PURPOSES:
        raise ValueError("reserved purpose")
    prefix = (44 | HARDENED, 60 | HARDENED, erc_number() | HARDENED)
    return prefix + (d | HARDENED, a | HARDENED, p | HARDENED, k, w)


def path_string(d: int, a: int, p: int, k: int, w: int) -> str:
    path_indices(d, a, p, k, w)
    return f"m/44'/60'/{erc_number()}'/{d}'/{a}'/{p}'/{k}/{w}"


def chain_level(chain_id: int) -> int:
    if not 0 < chain_id < HARDENED:
        raise ValueError("chain ID out of scope")
    return chain_id


def signing_policy(k: int, chain_id: int, authorization: bool) -> str:
    # "sign", "confirm" (warn and ask the user) or "refuse".
    if authorization and chain_id == 0:
        return "refuse"
    return "sign" if chain_id == k else "confirm"
```

Once `ERC_NUMBER` is set, the address follows from any BIP-32 implementation, for example with `eth_account`:

```python
from eth_account import Account

Account.enable_unaudited_hdwallet_features()
path = path_string(PROTOCOLS["railgun"], 0, 0, chain_level(1), 0)
acct = Account.from_mnemonic(mnemonic, account_path=path)
```

## Security Considerations

**Non-hardened levels.** As stated in BIP-32, the extended public key of a node together with the private key of any of its non-hardened children reveals the private key of that node. With this layout, an extended public key of a `(d, a, p)` node at depth 6 plus one leaked leaf private key reveals every key of that `(d, a, p)` subtree, on every chain. The hardened levels `d'`, `a'` and `p'` stop the leak there. Wallets SHOULD NOT export the extended public key of a subtree whose leaf private keys are used outside the signer, for instance gas keys held by a server. Such keys SHOULD live under a dedicated account `a`.

**Delegation authority.** The key at any path of this subtree can sign EIP-7702 authorizations and replace the delegate of its account. Whoever holds the key controls the account, whatever the delegate code enforces. Wallets and signers SHOULD display the chain ID, the delegate address and the nonce of an authorization tuple before signing it. An authorization whose chain ID is `0` would be valid on every chain; keys of this subtree never sign one.

**Application scoping.** A host that lets an application derive keys, such as a privacy protocol plugin executing calls after a withdrawal, SHOULD give it access to `m/44'/60'/N'/d'` for the protocol it serves, or to `m/44'/60'/N'/d'/a'/p'` for one purpose, and never to other protocols, other purposes or keys outside this ERC. Because `d'`, `a'` and `p'` are hardened, a compromised application then controls the addresses of that subtree and nothing else. Granting single paths of main accounts, such as `m/44'/60'/0'/0/i`, exposes those accounts to the application.

**Prefix isolation.** Locking a dedicated application to `m/44'/60'/N'` or to `m/44'/60'/N'/d'` constrains that application only. Any application allowed on `m/44'/60'`, such as a generic Ethereum application, can also derive and sign with keys of this subtree.

**Signers restricted to a subtree.** A signer that restricts an application to `m/44'/60'/N'` or to `m/44'/60'/N'/d'` SHOULD take the values `d`, `a`, `p`, `k` and `w` from the application and build the path itself, rather than accept a full path, so that the application cannot reach keys outside its subtree. It SHOULD reject `k = 0` and reserved purposes, show the protocol, purpose and chain of the key in use, and apply the chain rules of this ERC before signing.

**Applications sharing a seed.** The protocol level prevents collisions between applications serving different protocols. Two applications serving the same protocol from the same seed still keep separate counters. The on-chain check before use reduces collisions between them, but it does not see an index the other application has reserved and not used yet.

**Separation and privacy.** Separate keys do not prevent addresses from being linked on chain. A transfer between two addresses of the same seed, such as funding a payment address from a gas address or bridging between the accounts of two chains, links them publicly. Signing with a key on a chain other than `k`, for instance to move bridged funds, makes the address active on two chains and links that activity; the warning shown before such a signature SHOULD say so. Wallets that offer purpose or chain separation for privacy SHOULD avoid direct transfers between the separated addresses.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
