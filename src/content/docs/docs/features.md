---
title: Wren features and boundaries
description: Understand Wren's signing controls, privacy, supported features, and test limits.
sidebar:
  label: Features and boundaries
  order: 2
---

Wren desktop manages permissions, review, signing, and transaction submission for browser dapps and native apps. The [Wren repository](https://github.com/jorphex/wren) records protocol details and test coverage.

This page describes desktop features. [Wren Mobile for Android](/docs/getting-started/android/) has separate installation and support limits.

:::caution[Security status]

Wren `0.1.16` and Companion `0.1.3` are published releases. Wren has no independent security audit. Linux x64 is the qualified desktop target. Windows x64 is an unsigned, unqualified preview. macOS x64 and arm64 are ad-hoc signed, unnotarized, and unqualified previews. Use test accounts with no valuable assets while you evaluate Wren.

The [Wren release](https://github.com/jorphex/wren/releases/tag/v0.1.16) and [Companion release](https://github.com/jorphex/wren-companion/releases/tag/v0.1.3) provide files, checksums, compatibility metadata, and attestations.

:::

## Desktop approval and signing

Wren reviews these requests:

- Account access and permissions.
- Network additions and switches.
- Transactions, calldata, and token approvals.
- Personal messages, typed data, SIWE sign-in messages, and token permits.
- Sequential, non-atomic EIP-5792 wallet calls.
- Simulation results and supported call traces from the configured RPC.

Wren checks requests and simulates transactions when possible. It does not make an unsafe request safe. Check the destination, account, network, amounts, approvals, and calldata before signing. Compare the request with the hardware-device display when supported.

Queued transactions remain read-only while another transaction is active. After submission, Wren opens the next request. Confirmation and chain-reorganization checks continue in the background.

Simulation does not guarantee execution or outcome. If results are missing, failed, truncated, or incomplete, use another trusted review. Legacy `eth_sign` requests require explicit consent.

### Signing review details

Permit reviews show the account, token, amount, network, spender, expiry, and signature type. Approval reviews keep the requested, custom, unlimited, and revoke choices beside the resulting allowance.

The editor stays open during refreshes. **Your balance** shows the token balance. **Use balance** sets an allowance with full token precision. Wallet privacy hides the balance and disables this shortcut. **Retry** repeats a failed balance lookup.

Transaction reviews group actions, estimated asset changes, fees, nonces, contract data, and signer controls. Each asset movement remains in **Advanced details**. Reviews flag incomplete previews and highlight matching characters in lookalike addresses. A failed background refresh keeps the last usable review. Wallet Calls reviews show the starting nonce, maximum batch fee, and fee controls.

Required confirmations have a separate review. Changed requests require new token-access consent. Supported RPC traces can provide token-event previews. Wren checks the signed transaction against your approval before sending it. A reviewed contract address can be saved to Contacts.

Signature requests show live signing progress in the footer.

The account **Approvals** list checks and revokes observed ERC-20 allowances, NFT permissions, and standing Permit2 allowances on supported networks. [Manage token approvals](/docs/use-wren/accounts/#manage-token-approvals) describes its coverage limits.

Support depends on the request and signer. Wren rejects unsupported transaction types and fields. It does not rewrite them. Type-3 blob transactions are unsupported. Permit and SIWE reviews do not execute a permit contract or authenticate a web session.

The [threat model](https://github.com/jorphex/wren/blob/main/THREAT_MODEL.md), [RPC compatibility reference](https://github.com/jorphex/wren/blob/main/RPC_COMPATIBILITY.md), and [supported standards](https://github.com/jorphex/wren/blob/main/SUPPORTED_EIPS.md) define the exact limits.

## Privacy Pools

Open **Send** → **Privacy Pools** with a Wren software signer. Privacy Pools supports ETH and USDC on Ethereum and Base. You can shield funds, make a private payment, or unshield to a saved wallet.

Shielded deposits must pass screening before payments or unshielding. Review the quoted payout and fees before approval. Payouts are public. Timing and amounts can link payouts to deposits. Privacy Pools does not guarantee anonymity. Live checks for this release are pending.

0xbow provides screening and relayed payments. The relayer receives the payout address, amount, proof, and encrypted note data. RPC note lookups can associate pool commitments with your wallet. Private payouts need an RPC that can read finalized state.

Recovery with [external services paused](/docs/use-wren/settings/#external-services) uses cached proof files. A profile without those files needs a download with services enabled. Opening with services paused may require an archive RPC.

## Local wallet and contract tools

Wren creates encrypted local wallets with a 12-word recovery phrase or an Ethereum private key. It uses the operating system's secure random generator. Setup requires password and backup confirmation. Wren shows the secret only during setup.

Wren clears a copied secret after one minute if the clipboard is unchanged. Clipboard history or another program may retain the secret.

In **Send**, the amount stays editable during a **Max** quote. Expired Max quotes refresh in place.

The dashboard prepares contract deployments from complete EVM creation data and optional native value. It does not compile Solidity or Vyper. Deployment uses RPC gas, simulation, and nonce checks, followed by the normal review, signing, and single submission.

Wren also publishes Solidity or Vyper source for existing contracts and confirmed Wren deployments. It checks local compiler, Foundry, or Hardhat files against the chain and contract. Supported Vyper 0.4.3 `solc_json` artifacts include source checksums, which Wren verifies. A matching saved submission opens its status instead of starting again.

Sourcify is the primary publication service. Etherscan V2 is an optional fallback on supported networks. Published source is public. Wren cannot withdraw it.

If the dashboard cannot open, **Try again** and **Reload dashboard** provide recovery actions.

## Per-app permissions and network routes

Each app has a separate permission record for accounts, wallet methods, enabled chains, app identity, and expiry. Wren checks active and queued requests against that record.

Each app also has its own network route. An authorized app can switch to an enabled network without changing another app's route. There is no wallet-wide network selection.

**Control center** → **Connected apps** lists saved access and default networks. Browser origins and authenticated local apps have separate identities and revocation controls.

![Each app has its own account permission and network route in Wren. Changing one route does not change the other.](../../../assets/docs/wren-per-app-routes.svg)

See [Manage app access](/docs/use-wren/accounts/#manage-app-access) and [Manage networks](/docs/use-wren/networks/) for instructions.

## Wren Companion

Companion connects browser pages to Wren through EIP-1193 and EIP-6963. It identifies the requesting origin and carries requests. It does not hold wallet keys, grant permissions, approve requests, or sign wallet requests.

Companion `0.1.3` uses mutually authenticated protocol 3. Pairing compares a six-digit code in both apps. Matching codes authenticate the installations, not the computer or browser profile.

Companion `0.1.3` needs Wren `0.1.11` or a later compatible build. The extension updates separately. Chrome, Brave, and Firefox have store packages. Verified archives are also available. Chrome and Firefox archives are not interchangeable.

Companion has no telemetry or remote code. Its [security policy](https://github.com/jorphex/wren-companion/blob/main/SECURITY.md) and [privacy policy](https://github.com/jorphex/wren-companion/blob/main/PRIVACY.md) describe data use.

[Install and pair Companion](/docs/getting-started/companion/) covers store links, code comparison, update warnings, changed identities, and pairing resets.

## Activity details

While open, Wren monitors direct transactions and standard token transfers for saved addresses on enabled, connected networks. Activity with no known submitting app shows **Observed on** followed by the network. Monitoring resumes after reconnects. Manual searches scan earlier finalized blocks through your RPC. Internal calls need traces. Sampled RPCs lacked that evidence.

Activity details show the type, result, app, network, account, and exact times. Wren retrieves supported methods and transfers from the configured RPC. Local calldata decoding remains available when remote metadata fails. Wren checks the saved hash, sending account, and canonical block when available. It labels incomplete evidence.

The 90-day Activity ledger stores record IDs, accounts, origins, chains, submitted hashes, and optional canonical block references. It excludes fetched transaction bodies, calldata, opaque decoded bytes, recipients, and amounts. Profile backups exclude the ledger.

[Review Activity](/docs/use-wren/activity/) covers monitoring, notifications, details, and clearing history.

## Accounts and signers

Wren supports these account types:

- Hardware accounts with GridPlus Lattice1, Ledger, or Trezor.
- New local wallets with a 12-word recovery phrase or private key.
- Imported recovery phrases, private keys, or keystore JSON files.
- Watch-only accounts that can inspect data but cannot sign.

Wren stores local signer data in encrypted signer workers. New wallets require backup confirmation.

Trezor requires Suite Desktop on the same computer. Connection, signing, and reconnect passed user testing on an earlier `0.1.13` build. Full physical qualification remains pending. Earlier Safe 7 and Model One tests covered direct USB access. Model One has documented signing limits. Other Trezor models and Safe 7 Bluetooth are not physically qualified.

Lattice1 has user-test evidence from `0.1.12`. Ledger has automated coverage but has not been physically requalified. These labels describe project evidence, not security certification.

[Manage accounts](/docs/use-wren/accounts/) covers setup. [Signer and platform support](https://github.com/jorphex/wren/blob/main/HARDWARE_SUPPORT.md) records device and platform test limits.

## Networks, RPC, and privacy

Wren has no first-party hosted backend. Requests go to configured services:

| Service | Use and data received |
| --- | --- |
| PublicNode or your selected RPC | Network reads and transaction submission. Receives your IP address and requests, including queried addresses, calldata, and signed transactions. |
| DefiLlama and GeckoTerminal | USD prices. Receive your IP address, network IDs, and token IDs. No wallet addresses or balances. |
| IPFS.io or your gateway | Token metadata. Receives your IP address and the requested content ID and path. |
| 0xbow | Privacy Pools screening and relayed payouts. Receives your IP address, chain queries, and payout details. |
| Pinata or IPFS.io | Pool proof files. Receives your IP address and the requested circuit content ID. Wren checks pinned hashes. |
| Yearn Kong | Fixed Earn catalog request. No account addresses, balances, or transaction details. |
| Reviewed CoinGecko host | Recognized token artwork. Wren does not load arbitrary remote artwork. |
| Resolver gateways | Off-chain ENS. Receive your IP address and name or address lookups. |
| GitHub | Desktop update checks. Receives your IP address and release requests. |
| Alchemy, optional | ERC-20 lookup on Base and Robinhood Chain. Receives your IP address, selected wallet address, network, and API key. Wren checks results through your RPC. |
| Trezor Suite Desktop | Local device access. Suite handles device prompts and device metadata requests. |

In **Settings** → **Privacy** → [**External services**](/docs/use-wren/settings/#external-services), turn off **Allow external services** to disable optional requests, or turn off individual features. These controls cover every service above except configured RPCs and signer connections, including Trezor Suite Desktop, which stay connected.

Network settings offer **Custom** and **Local** RPC endpoints. [Token pricing](/docs/use-wren/tokens/#usd-values-and-missing-prices) explains price coverage and refresh timing.

Explorers and protocol sites open only when selected. Wren does not contact Pylon or send addresses to an NFT indexer. The inherited NFT panel is disabled.

The [network data reference](https://github.com/jorphex/wren/blob/main/README.md#privacy) and [threat model](https://github.com/jorphex/wren/blob/main/THREAT_MODEL.md) describe other requests and data access.

## Contacts and Earn

Contacts stay on this device. Saved names can appear during review without changing the address or signed data.

Earn provides a fixed Yearn catalog on Ethereum and Base. It supports deposits, withdrawals, approvals, and revocations. Watch-only accounts can inspect positions but cannot transact. Vaults carry smart-contract and strategy risk.

[Use Earn](/docs/use-wren/earn/) covers the controls. The [Yearn Earn reference](https://github.com/jorphex/wren/blob/main/YEARN_EARN.md) defines supported products and test coverage. [Manage tokens](/docs/use-wren/tokens/) covers token display and discovery.

## Backups and profile import

Profile backups use a password you choose. Wren cannot recover that password. Restore replaces the profile rather than merging it. The [backup and restore instructions](/docs/use-wren/settings/#export-an-encrypted-backup) cover export, inspection, and replacement.

The one-time [Frame profile import](/docs/getting-started/install/#import-a-frame-profile) copies validated settings and encrypted signer files. It leaves the active Frame profile unchanged.

## Current unsupported boundary

Wren desktop does not support these uses:

- Windows, macOS, or Linux arm64 as qualified desktop targets. Windows x64 and macOS x64 and arm64 have unqualified preview packages.
- Direct Trezor Safe 7 Bluetooth access.
- Smart accounts, ERC-4337 user operations, or WalletConnect.
- Atomic EIP-5792 execution, EIP-4844 type-3 blob transactions, or externally supplied EIP-7702 authorization input.

[Advanced execution boundaries](https://github.com/jorphex/wren/blob/main/EXECUTION_BOUNDARIES.md) defines transaction limits. [Signer and platform support](https://github.com/jorphex/wren/blob/main/HARDWARE_SUPPORT.md) records device and operating-system tests.
