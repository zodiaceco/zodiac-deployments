# Zodiac

[![Build Status](https://github.com/zodiaceco/zodiac-deployments/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/zodiaceco/zodiac-deployments/actions/workflows/ci.yml?query=branch%3Amaster)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](https://github.com/gnosisguild/CODE_OF_CONDUCT)

Open infrastructure for self-custody. Zodiac is a set of modular onchain contracts for operating [Safe](https://safe.global) accounts with institutional-grade policies: scoped permissions, time delays and programmable execution, enforced by the account itself rather than by an offchain service.

Teams use Zodiac to run treasuries, custody platforms, automation and AI agents on Safe without giving every operator full signer power. DAOs use the same contracts to connect onchain governance to their Safe.

This repository is the registry of Zodiac's deployed contracts: canonical addresses, per-version ABIs and verified sources for every supported network, published as [`@zodiaceco/deployments`](https://www.npmjs.com/package/@zodiaceco/deployments), plus the tooling we use to deploy and verify them. Learn more at [zodiac.eco](https://zodiac.eco) and in the [documentation](https://docs.zodiac.eco).

## How Zodiac works

Zodiac extends a Safe, or any account that implements [`IAvatar`](https://github.com/zodiaceco/zodiac-core/blob/master/contracts/interfaces/IAvatar.sol), with three kinds of contracts. The account keeps the assets and its address; the contracts decide who can act through it and under which conditions.

- **Modules** give the account an additional way to initiate transactions, for example governance outcomes or messages from another chain. They import `Module.sol`.
- **Modifiers** sit between a module and the account and constrain what gets through. Roles enforces fine-grained permissions; Delay adds a cancellable time lock. They import `Modifier.sol` and expose `IAvatar` themselves, so they can be chained.
- **Guards** run checks before and after each transaction. They import `BaseGuard.sol`.

The base contracts live in [zodiac-core](https://github.com/zodiaceco/zodiac-core).

## Overview

This repository contains the Zodiac mastercopy registry and tooling: a small TypeScript SDK with the known Zodiac contracts, their canonical addresses and per-version ABIs, plus a maintenance CLI that extracts deployed mastercopies (ABI, source and deployment data) from block explorers into a versioned `mastercopies/` folder.

The Zodiac core contracts (`Module.sol`, `Modifier.sol`, `BaseGuard.sol`, `ModuleProxyFactory.sol`, etc.), along with their tests, live in [zodiac-core](https://github.com/zodiaceco/zodiac-core). If you are building a module, modifier, or guard, use the `@gnosis-guild/zodiac-core` package.

### Installation

```bash
npm install @zodiaceco/deployments
```

The package ships both ESM and CommonJS builds. It was previously published as
`@gnosis-guild/zodiac`, which no longer receives updates.

### Usage

The npm package publishes the SDK (`MastercopyName`, `CanonicalAddresses`,
`SupportedNetworks`, `getZodiacModuleAddress`, and `getZodiacModuleAbi`) and
the `mastercopies/` artifacts, without their `source.json` files. The
maintenance CLI is **not** published to npm.

```ts
import { getContract, type Abi, type Address, type Client } from "viem";
import {
  getZodiacModuleAbi,
  getZodiacModuleAddress,
  MastercopyName,
} from "@zodiaceco/deployments";

function connectDelayModule(client: Client) {
  return getContract({
    address: getZodiacModuleAddress(MastercopyName.DELAY, "1.1.1") as Address,
    abi: getZodiacModuleAbi(MastercopyName.DELAY, "1.1.1") as Abi,
    client,
  });
}
```

Both helpers accept an exact version or a semver range (defaulting to `"*"`,
where the latest matching version wins), and throw for an unknown or
known-faulty mastercopy.

The raw artifacts are importable as JSON, for example to place a mastercopy at
its canonical address in a local test node:

```ts
import delay from "@zodiaceco/deployments/mastercopies/delay/1.1.1/Delay/deployment.json" with { type: "json" };

await testClient.setCode({
  address: delay.address as Address,
  bytecode: delay.runtimeCode as Hex,
});
```

`setCode` skips the constructor; to run it, send `initCode` and `salt` to the
`factory` instead. A `deployment.json` always has `address`; `factory`, `salt`,
`initCode` and `runtimeCode` are present only when they could be recovered.

To deploy module proxies or mastercopies (`encodeDeployProxy`,
`predictProxyAddress`, `encodeDeploySingleton`, `predictSingletonAddress`) or
import the base Solidity contracts (`Module.sol`, `Modifier.sol`,
`BaseGuard.sol`), install
[`@gnosis-guild/zodiac-core`](https://github.com/zodiaceco/zodiac-core):

```bash
npm install @gnosis-guild/zodiac-core
```

```solidity
pragma solidity ^0.8.24;

import "@gnosis-guild/zodiac-core/contracts/core/Module.sol";

contract MyModule is Module {
  /// insert your code here
}
```

### Maintenance CLI

The `mastercopies/` artifacts are produced and managed with a CLI that runs the
TypeScript source directly with [Bun](https://bun.sh) (no build needed). Every
command is driven by the known-contract registry — you pass a name and version,
not an address, and unknown names/versions error out.

```bash
bun install

bun run extract <name> <version> [network]             # explorer -> mastercopies/
bun run deploy <name> <version> [--network a,b]        # deploy missing contracts on each network
bun run deploy:list <name> [version] [--network a,b]   # report per-network deployment status
bun run verify <name> <version> [--network a,b]        # verify deployed contracts on each explorer
bun run verify:list <name> [version] [--network a,b]   # report per-network verification status
bun run abigen                                         # mastercopies/ -> src/sdk/abis (runs before every build)
```

**`extract`** captures one mastercopy into `mastercopies/` and replaces the
existing folder after validating the new artifact. It uses `[network]` when
given and tries a default set of networks otherwise. The explorer provides the
verified source, ABI, and deployment transaction hash. The CLI reads the
transaction over RPC to recover the factory, init code, and salt, and reads the
runtime bytecode over RPC. The recovered inputs let `deploy` reproduce the
address on networks that have the factory. If deployment recovery fails, the
artifact still records the address, ABI, and source. The CLI discovers linked
libraries from the compiler input and extracts them recursively. It writes one
folder for the main contract and one for each linked library.

```
mastercopies/<name>/<version>/<contract>/abi.json
mastercopies/<name>/<version>/<contract>/source.json       # standard-JSON compiler input
mastercopies/<name>/<version>/<contract>/deployment.json   # address, plus factory, salt, initCode and runtimeCode when recovered
```

**`deploy`** redeploys those contracts to their canonical addresses on each
configured network (via the ERC-2470 / Nick CREATE2 singleton factories),
skipping any that already exist; **`verify`** submits the bundled source to each
network's explorer (Etherscan V2, or a chain-specific Etherscan-compatible
explorer — e.g. a Blockscout instance — where Etherscan V2 is unavailable) and
to Sourcify on every chain Sourcify supports. The explorer decides whether a
network passes; a failed Sourcify submission is reported as a warning and
retried on the next run, and an unreachable Sourcify doesn't fail a network the
explorer reports as verified — except where Sourcify is the only option, as on
BOB. Rate-limited requests are retried a few times with a doubling backoff
before giving up. The `list` subcommands report status without making changes,
for every known version unless `[version]` is given. `--network` limits a
command to the given networks (names or chain ids).

#### Environment

Configure these in a `.env` file — see `.env.sample`:

- `ETHERSCAN_API_KEY` — Etherscan V2 key, shared by every chain on Etherscan V2.
  Override per network with `ETHERSCAN_API_KEY_<NETWORK>` (e.g. for a
  chain-specific explorer such as Scrollscan). The Blockscout explorers (Ink,
  Robinhood) ignore it, and Sourcify needs none. Used by `extract` and `verify`.
- `ALCHEMY_KEY` — optional; used for RPC on the chains Alchemy serves. Public
  endpoints are used otherwise.
- `MNEMONIC` — signer used by `deploy` (local signing, the default).
- `DEPLOY_VIA_FRAME` — set to a truthy value (`1`/`true`/`yes`/`on`) to sign
  `deploy` transactions through a locally running [Frame](https://frame.sh)
  wallet instead of `MNEMONIC` (e.g. to use a hardware wallet). When enabled,
  Frame must be running and `MNEMONIC` is ignored.

## Contracts

### Permissions and execution

- **[Roles](https://github.com/zodiaceco/zodiac-modifier-roles)**: role-based permissions for any address, scoped down to targets, functions, parameters, call types and value, with allowances for rate-limited spending.
- **[Delay](https://github.com/zodiaceco/zodiac-modifier-delay)**: a time lock between when a transaction is proposed and when it executes, during which it can be cancelled.

### Governance and cross-chain

- **[Reality](https://github.com/zodiaceco/zodiac-module-reality)**: executes transactions based on outcomes reported through Reality.eth, for example Snapshot votes.
- **[Governor](https://github.com/zodiaceco/zodiac-module-oz-governor)**: onchain governance for a Safe, based on [OpenZeppelin Governor](https://docs.openzeppelin.com/contracts/4.x/api/governance).
- **[Bridge](https://github.com/zodiaceco/zodiac-module-bridge)**: lets an address on one chain control a Safe on another through an arbitrary message bridge.
- **[Exit](https://github.com/zodiaceco/zodiac-module-exit)**: lets token holders redeem a token for a pro-rata share of the account's assets.

### Guards

- **[Scope](https://github.com/gnosisguild/zodiac-guard-scope)**: limits the addresses and functions an account's owners can call. For new setups, use Roles.

### Built by others

Zodiac is an open standard; these contracts are built and maintained by other teams.

- **[Optimistic Governor](https://docs.outcome.finance/optimistic-governance/what-is-the-optimistic-governor)** (Outcome Finance): executes Snapshot results through UMA's optimistic oracle.
- **[Tellor](https://github.com/tellor-io/snapshot-zodiac-module)** (Tellor): executes Snapshot results using the Tellor oracle.
- **[Safe Minion](https://github.com/HausDAO/MinionSummonerV2/blob/main/contracts/SafeMinion.sol)** (DAOHaus): lets a Moloch v2 DAO manage a Safe.
- **[Usul](https://github.com/SekerDAO/Usul)** (SekerDAO): token-based governance with swappable voting strategies.
- **[Meta](https://github.com/cardstack/cardstack-meta-guard)** (Cardstack): combines several guards into one.

Built a Zodiac-compatible contract? See the [contribution guidelines](https://github.com/zodiaceco/zodiac-deployments/blob/master/CONTRIBUTING.md) to add it here.

## Audits

Every Zodiac contract has been audited by independent auditors. The reports are listed in [audits](https://github.com/zodiaceco/zodiac-deployments/tree/master/audits).

## Support

Questions about Zodiac? Join the [Discord](https://discord.gg/gnosisguild). Follow [@zodiaceco](https://x.com/zodiaceco) on X for updates, and learn more at [zodiac.eco](https://zodiac.eco).

### Security and Liability

All contracts and tooling are WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

### License

Zodiac is created under the [LGPL-3.0+ license](https://github.com/zodiaceco/zodiac-deployments/blob/master/LICENSE).
