---
title: Release notes
description: Review user-facing changes in Wren and Wren Companion.
sidebar:
  label: Release notes
  order: 3
---

These notes cover installation, compatibility, security, and daily use. Each linked GitHub release provides the files, checksums, compatibility metadata, and attestations.

## Release boundary

Wren has no independent security audit. Linux x64 is the qualified desktop target, and its packages are unsigned. Windows x64 is an unsigned, unqualified preview. macOS x64 and arm64 are ad-hoc signed, unnotarized, and unqualified previews. Use a disposable profile and test accounts while you evaluate a release.

Simulation, decoded labels, and guardrails provide review evidence. They do not guarantee transaction safety. See [Signer and platform support](https://github.com/jorphex/wren/blob/main/HARDWARE_SUPPORT.md) for the current qualification boundary.

Before installation, verify the selected file against `SHA256SUMS` and the available GitHub attestations. Current Wren releases include build and software bill of materials (SBOM) attestations. Checksums and attestations do not create a trusted Windows or Apple publisher. See [Verify a download](/docs/getting-started/install/#download-and-verify-wren).

## Current releases

Wren `0.1.16` was released December 8, 2026. It replaces the earlier desktop releases listed below. Wren Mobile `0.1.0` for Android was released December 8, 2026. Companion `0.1.3` was released October 1, 2026.

Use Companion `0.1.3` with Wren `0.1.11` or a later compatible desktop build. Install the desktop update first. Companion `0.1.2` also works with Wren `0.1.16`.

### Wren 0.1.16

Wren `0.1.16` improves notifications, Send, Sweep, and automatic token discovery.

- Shows account, network, origin, and short transaction details in desktop notifications. Pending alerts include elapsed time. Selecting an alert opens Activity details.
- Keeps Send amounts editable during **Max** quotes and refreshes expired quotes in place. Aligns Send and Sweep controls and recipient copy buttons.
- Discovers unknown incoming ERC-20 tokens from monitored activity. Expands Multicall3 catalog discovery to verified chains.
- Shows live signing progress in signature-request footers. Clarifies hardware hash-only and token approval wording.
- Improves Privacy Pools relay recovery and validation. Adds illustrations to Activity, Approvals, and Privacy Pools empty states.

The Linux x64 candidate at `4ac35327` passed automated unit tests, lint, security boundary checks, and renderer bundling. Installed-app upgrades and live Privacy Pools checks are pending.

[Download Wren 0.1.16](https://github.com/jorphex/wren/releases/tag/v0.1.16).

### Wren Mobile 0.1.0

The first public Android release supports `arm64-v8a`. iOS is not included.

- Adds local software and watch-only accounts, transaction and signature review, Send, Receive, Approvals, Activity, contacts, custom networks, and Yearn Earn flows.
- Connects dapps through WalletConnect v2 with per-session account and chain permissions.
- Uses Android Keystore and biometric or device unlock for local account protection.

The candidate at `e541456` passed automated checks and physical-device tests for onboarding, account creation and import, Send, and WalletConnect signing. Wren Mobile has no independent security audit. Start with a small test account and back up the recovery phrase.

Mobile and desktop run independently. They do not pair, sync, or share profiles. See [Install Wren on Android](/docs/getting-started/android/) for the APK and checksum instructions.

### Wren Companion 0.1.3

Companion `0.1.3` makes site connection retries more reliable.

- Stops connection checks after three seconds so another attempt can proceed.
- Prevents late replies from changing a retry or its network.
- Updates the active network after connection checks succeed.
- Lets sites request a network change when their assigned network is disabled.

Transaction and approval requests keep their existing wait behavior. Pairing protocol 3 and permissions are unchanged.

Update the extension separately from Wren. Both browser stores offer Companion `0.1.3`. See [Install and pair Companion](/docs/getting-started/companion/) for store links and verified release archives.

## Wren 0.1.15

Released December 4, 2026.

Wren `0.1.15` adds Privacy Pools for ETH and USDC on Ethereum and Base.

- Opens Privacy Pools from **Send** with a Wren software signer. Shield funds, make a private payment, or unshield to a saved wallet.
- Requires screening before shielded deposits can fund payments or unshielding. Review the quoted payout and fees before approval. Payouts are public. Timing and amounts can link them to deposits.
- Adds **Settings** → **Privacy** → **External services** to pause optional requests. Configured RPCs and signer connections remain available.
- Improves balance recovery after RPC interruptions. Activity and notification links use the configured explorer.
- Lets Earn withdraw BOLD directly from unstaked yBOLD.

The Linux x64 candidate at `bfff8822` passed automated package and renderer checks. Installed-app upgrades and live Privacy Pools checks are pending. Windows and macOS physical qualification remains pending.

See [Privacy Pools](/docs/features/#privacy-pools), [External services](/docs/use-wren/settings/#external-services), and [Manage yBOLD](/docs/use-wren/earn/#manage-ybold) for details.

[Download Wren 0.1.15](https://github.com/jorphex/wren/releases/tag/v0.1.15).

## Wren 0.1.14

Released November 30, 2026.

Wren `0.1.14` finds more tokens, searches earlier activity, and checks more approval types. Signing reviews make lookalike addresses and incomplete previews clearer.

- Adds automatic catalog discovery on Base and Robinhood Chain. Optional Alchemy lookup finds other ERC-20 holdings with your own API key.
- Fixes **Find tokens** balance checks through the configured RPC.
- Searches earlier activity and approvals in finalized block ranges through your RPC.
- Checks and revokes observed NFT permissions and standing Permit2 allowances on supported networks. Revocations use normal transaction review.
- Expands lookalike address checks and highlights matching characters during review.
- Marks incomplete transaction previews more clearly and speeds up fallback previews on ZKsync Era.
- Improves recovery from stalled balance updates.
- Adds macOS Keychain storage for Alchemy and Etherscan API keys.
- Adds **Save name** in account settings and refines Send and approval controls.
- Updates Ledger, icon, styling, and archive libraries.

See [Find tokens](/docs/use-wren/tokens/#find-tokens), [Find earlier activity](/docs/use-wren/activity/#find-earlier-activity), and [Manage token approvals](/docs/use-wren/accounts/#manage-token-approvals) for controls and limits.

The maintainer tested an earlier Linux x64 deb. The release deb passed an upgrade from `0.1.13` and paired with Companion `0.1.3` in Chrome and Firefox. Physical testing remains pending for Windows and macOS, including Keychain access after a macOS app update.

[Download Wren 0.1.14](https://github.com/jorphex/wren/releases/tag/v0.1.14).

## Wren 0.1.13

Released November 28, 2026.

Wren `0.1.13` simplifies signing reviews, adds **Find tokens**, and connects Trezor through Suite Desktop.

- Groups estimated asset changes. Individual movements remain in **Advanced details**.
- Adds a shortcut to save a reviewed contract address to Contacts.
- Adds **Find tokens** to check recent activity or the token catalog. You choose which tokens to add.
- Checks the signed transaction against your approval before sending it.
- Asks for confirmation before removing device protection or preparing a profile restore.
- Adds **Try again** and **Reload dashboard** when the dashboard cannot open.
- Moves Earn into the Control center grid, fixes rates, and removes Katana vaults. Use Yearn to manage existing Katana positions.
- Keeps Earn actions visible in shorter windows and hides the withdrawal form when withdrawal is unavailable.
- Makes selected options clearer and matches button feedback across the wallet.

Trezor requires Suite Desktop on the same computer. Saved accounts remain in Wren. See [Connect a Trezor](/docs/use-wren/accounts/#connect-a-trezor).

The Linux x64 candidate passed startup and deb-upgrade checks from `0.1.12`. The maintainer confirmed the rebuilt deb. Trezor Suite connection, signing, and reconnect passed user testing on an earlier `0.1.13` build. Full physical qualification of the Suite path remains pending.

[Download Wren 0.1.13](https://github.com/jorphex/wren/releases/tag/v0.1.13).

## Wren 0.1.12

Released November 7, 2026.

Wren `0.1.12` adds token approval management and clearer signing reviews. It improves balance reads, hardware support, and layout.

- Adds **Approvals** to check observed ERC-20 allowances and review revocations. Earlier approvals, NFT approvals, and signed permits are not included.
- Keeps the account, fee, and actions together in signing reviews. Raw data and advanced controls remain available.
- Shows spender names and readable token amounts when metadata is available. Adds token-event previews from supported RPC traces.
- Requires new token-access consent when the reviewed request changes. Detects unlimited token and NFT operator approvals in batches.
- Fixes Lattice transaction requests and supports Hyperliquid agent-approval messages.
- Improves balance reads on networks with RPC limits. Preserves token edits and custom metadata during background scans.
- Refines account setup, Earn, Settings, and transaction spacing. Keeps private-key creation visible under **Advanced**.
- Ends pending Trezor requests when the connection closes. Updates Electron, hardware wallet libraries, and other dependencies.

See [Manage token approvals](/docs/use-wren/accounts/#manage-token-approvals) for list coverage and controls.

[Download Wren 0.1.12](https://github.com/jorphex/wren/releases/tag/v0.1.12).

## Wren 0.1.11

Released October 1, 2026.

Wren `0.1.11` improves startup, wallet recovery, and signing.

- Starts when saved RPC latency is invalid and keeps wallet and network settings.
- Recovers failed or unresponsive wallet views.
- Limits transaction-check time and ignores late replies after cancellation.
- Prevents repeated **Sign** clicks during signer checks. Shows **Submitting** when sending starts.
- Uses an enabled network for new site connections.
- Updates Trezor USB support to Connect 10. Safe 7 signing, cancellation, and reconnect passed user testing on Linux. Model One has also been tested with Connect 10.

[Download Wren 0.1.11](https://github.com/jorphex/wren/releases/tag/v0.1.11).

## Wren 0.1.10

Released September 23, 2026.

Wren `0.1.10` adds activity from outside Wren and direct Firefox Companion installation links.

- Tracks direct transactions and standard token transfers for saved addresses on enabled, connected networks. Activity submitted elsewhere shows **Outside Wren**.
- Recognizes common approvals, deposits, and withdrawals. Private alerts omit amounts and addresses while Wren is hidden.
- Saves scan progress and resumes after reconnects and restarts. Monitoring starts at the current chain position and runs while Wren is open. Earlier history and internal-call traces are not included.
- Opens the Firefox Add-ons listing from Control center and onboarding. Companion `0.1.2` continues to use paired protocol 3.
- Updates Electron, React, Ledger libraries, and development tools.

See [Review Activity](/docs/use-wren/activity/) for monitoring and notification controls.

[Download Wren 0.1.10](https://github.com/jorphex/wren/releases/tag/v0.1.10).

## Wren Companion 0.1.2

Released August 22, 2026.

Companion `0.1.3` supersedes this release. Version `0.1.2` remains compatible with Wren `0.1.11`.

Wren Companion `0.1.2` improves connection reliability on Etherscan, BaseScan, and other Ethereum apps.

- Connects on apps that also check for MetaMask compatibility while continuing to identify itself as Wren.
- Shows the active network and the site's Wren or MetaMask setting more reliably, including on pages that use embedded frames.
- Handles sites that request a network switch before account access, including BaseScan's Base network flow.
- Keeps site setting changes tied to the exact requesting page in Chrome and Firefox.
- Keeps the last known network list visible during brief local disconnects or browser background restarts. It does not store accounts, requests, transactions, or page content in that list.
- Retains EIP-1193, EIP-6963, mutually authenticated pairing protocol 3, and the pairing and page-isolation boundaries from `0.1.1`.

[Download Companion 0.1.2 archives](https://github.com/jorphex/wren-companion/releases/tag/v0.1.2) for Chrome, Brave, or Firefox. For current store packages, see [Install and pair Companion](/docs/getting-started/companion/).

## Wren 0.1.9

Released September 9, 2026.

Wren `0.1.9` adds token prices and a shortcut to set allowances. It also refines wallet navigation and reduces package size.

- Approval and permit editors show **Your balance**. **Use balance** sets a custom allowance with full token precision. Wallet privacy hides the balance and disables the shortcut.
- GeckoTerminal supplies Robinhood Chain token prices and missing quotes on seven other networks. Requests send network and token IDs, not wallet addresses or balances. See [token prices](/docs/use-wren/tokens/#usd-values-and-missing-prices).
- Prices appear as lookups finish. Missing quotes retain the last known value, when available. Quotes without price history show no percentage change.
- **Receive** opens on click. Click outside the panel to close it.
- Token actions and selected controls are clearer. Portfolio totals no longer have status captions below them.
- Updates Electron and other dependencies. Removes unused packages and reduces packaged development files.

[Download Wren 0.1.9](https://github.com/jorphex/wren/releases/tag/v0.1.9).

## Wren 0.1.8

Released September 5, 2026.

Wren `0.1.8` shortens text and clarifies transaction states in full and compact windows.

- **Receive** shows a QR code, the full address, and **Copy address** in a small panel.
- Portfolio totals show when prices or balances are missing or still loading.
- Settings use five groups: **General**, **Privacy**, **Connections**, **Security**, and **Advanced**. First launch opens account setup.
- **Send** separates account and asset fields. Progress distinguishes review, signing, submission, confirmation, and an unconfirmed broadcast.
- Funding summaries mark rounded amounts as approximate. Select **Exact amounts** to see precise values in the same rows.
- Reviews keep the main decision first and technical details available. Actions remain accessible in compact windows.
- Earn keeps **Your position** visible. During a cooldown, **Deposit** opens its amount form and **Cancel cooldown** remains available.

[Download Wren 0.1.8](https://github.com/jorphex/wren/releases/tag/v0.1.8).

## Wren 0.1.7

Released September 4, 2026.

Wren `0.1.7` keeps transaction reviews stable during background updates. It also improves token approval changes and contract source verification.

- Keeps a usable transaction review in place while Wren refreshes fees and execution checks. A failed background refresh does not replace the usable result.
- Normalizes valid transaction quantities, including values with leading zeroes, before it sends them to an RPC endpoint.
- Refreshes gas and fee evidence for the request that you recheck. A failed check stays recoverable and does not show a raw RPC response.
- Keeps the token approval editor open when you select the requested, custom, unlimited, or revoke amount. It shows the selected allowance immediately.
- Accepts integrity-bearing Vyper 0.4.3 `solc_json` artifacts after it checks envelope metadata and each source checksum.
- Accepts checksummed contract addresses. A matching saved verification submission opens its existing status instead of starting another publication attempt.
- Keeps Linux x64 qualified, Windows x64 unsigned and unqualified, and macOS x64 and arm64 ad-hoc signed, unnotarized, and unqualified.

[Download Wren 0.1.7](https://github.com/jorphex/wren/releases/tag/v0.1.7).

## Wren 0.1.6

Released September 3, 2026.

Wren `0.1.6` makes transaction reviews clearer and restores direct access to locked accounts.

- Groups the decoded action, estimated asset changes, fees, nonce, contract data, and signer actions in transaction reviews. **Raw data** excludes internal Wren bookkeeping.
- Shows requested, custom, unlimited, and revoke choices together in token approval reviews. The selected allowance remains visible.
- Shows submitted, confirming, and confirmed states. Provides the hash, explorer, cancel, and speed-up actions when applicable.
- Recovers supported methods and transfers in Activity from transaction data and confirmed receipts. Local calldata decoding remains available when remote metadata is unavailable.
- Restores account renaming. Local names remain separate from ENS names.
- Opens the required password, device PIN, passphrase, or reconnect flow when you select a locked account.
- Renames **App activity** to **Connected apps** and uses one access rule for the badge and list.
- Lets a known app switch to another enabled chain without another approval screen or account exposure. Unknown apps and unavailable chains fail closed.
- Keeps Linux x64 qualified, Windows x64 unsigned and unqualified, and macOS x64 and arm64 ad-hoc signed, unnotarized, and unqualified.

[Download Wren 0.1.6](https://github.com/jorphex/wren/releases/tag/v0.1.6).

## Wren 0.1.5

Released August 31, 2026.

Wren `0.1.5` improves Activity, Control center, wallet, and request-review workflows.

- Opens each Activity row as a keyboard-accessible detail view. Supported entries retrieve bounded context from the configured RPC. Wren checks retained identifiers and labels incomplete evidence instead of guessing.
- Keeps limited transaction references for the 90-day Activity window. It excludes fetched transaction bodies, calldata, opaque bytes, recipients, and amounts from Activity history and profile backups. An unchanged transaction does not recreate cleared Activity, but a newer update can appear again.
- Adds persistent Control center navigation, clearer signing and watch-only account groups, and direct account and network actions.
- Adds a wallet portfolio summary, direct Send, address Copy and QR actions, a clearer next-request summary, and direct Chrome Web Store routing for Companion.
- Clarifies permit, token approval, Wallet Calls, and EIP-7702 revocation reviews.
- Uses a consistent visual hierarchy across the dashboard, wallet, requests, balances, and management views.
- Restores legacy Frame colors during migration and merges mixed-case account keys without losing account records.
- Keeps Linux x64 qualified, Windows x64 unsigned and unqualified, and macOS x64 and arm64 ad-hoc signed, unnotarized, and unqualified.

[Download Wren 0.1.5](https://github.com/jorphex/wren/releases/tag/v0.1.5).

## Wren 0.1.4

Released August 24, 2026.

Wren `0.1.4` is an urgent transaction-reliability release for Base and other recognized OP Stack networks.

- Restores native and ERC-20 Sends on Base, Base Sepolia, Optimism, Optimism Sepolia, Zora, and recognized legacy OP Stack networks.
- Waits for fresh OP Stack fee evidence before initial approval. **Recheck** refreshes gas, fee, and balance evidence. Wren does not sign or broadcast when required evidence is missing or invalid.
- Lets you recheck a request that Wren `0.1.3` retained after you install Wren `0.1.4`.
- Lets you inspect queued transactions read-only. After Wren submits the current transaction, it opens the next request and continues confirmation and reorganization monitoring in the background. Repeated updates no longer restart completion or duplicate activity.
- Keeps funding warnings and **Recheck** controls in stable positions. **Send** and **Review Send** use one continuous panel background.
- Limits compiler-version validation work for malformed source input and makes release SBOM identity consistent across Linux, Windows, and macOS.
- Adds ad-hoc-signed, unnotarized Intel and Apple Silicon macOS previews. They have no trusted Apple publisher or automatic updates. Physical qualification is pending.
- Keeps Linux x64 as the qualified target and keeps the Windows x64 preview unsigned and unqualified.

[Download Wren 0.1.4](https://github.com/jorphex/wren/releases/tag/v0.1.4).

## Wren 0.1.3

Released August 22, 2026.

Upgrade before you retry an OP Stack Send that remains at **Funding check unavailable**.

Wren `0.1.3` adds local wallet creation and contract tools. It also makes transactions, browser connections, permissions, and restart recovery clearer and more reliable.

- Creates an encrypted local wallet with a new 12-word recovery phrase or Ethereum private key. Wren confirms the password and backup, shows the secret only during setup, and clears an unchanged copied secret from the clipboard after one minute.
- Prepares contract deployments from complete creation data, then simulates, reviews, signs, and sends them through the normal transaction flow.
- Publishes Solidity or Vyper source for existing contracts and confirmed Wren deployments. Wren checks supported compiler, Foundry, and Hardhat build files against the selected contract before publication. Sourcify is the primary service, with an optional Etherscan V2 fallback on supported networks.
- Keeps submitted transactions visible for confirmation and avoids sending again when the result is unknown. Send, Connected Apps, network editing, endpoint failover, signer removal, and Earn have clearer states and stronger recovery behavior.
- Upgrades profiles from Wren `0.1.2` without resetting encrypted signers, permissions, connected apps, networks, contacts, tokens, or activity.
- Saves generated accounts, transaction intent, access changes, signer removal, and source-publication state before reporting success or taking irreversible follow-up actions.
- Improves keyboard, screen-reader, focus, scaling, and short-height behavior across wallet creation, account access, transactions, networks, deployment, and source publication.
- Adds `Wren-Setup-0.1.3-unsigned-x64.exe` as a Windows x64 preview. It is a one-click current-user installer, may be shown as an unknown publisher, and is not platform-qualified.

[Download Wren 0.1.3](https://github.com/jorphex/wren/releases/tag/v0.1.3).

## Wren 0.1.2 and Wren Companion 0.1.1

Released August 19, 2026.

### Wren 0.1.2

Wren `0.1.2` is a security, reliability, and wallet-safety update.

- Fails closed when Chromium sandboxing is unavailable or disabled.
- Tracks canonical receipts across chain reorganizations, replacements, speed-ups, and cancels. It also recovers review requests that do not have sufficient funding.
- Adds ERC-7811 asset discovery and a read-only inspector for transactions, calldata, EIP-712 data, and supported JSON-RPC requests.
- Adds optional dapp guardrails, stronger recipient review, safer native Max, reviewed token/native Sweep calls, and confirmed-recipient history.
- Adds stronger operating-system and hardware-signer protection. It also minimizes browser transport identity retained during Companion authentication.

[Download Wren 0.1.2](https://github.com/jorphex/wren/releases/tag/v0.1.2).

### Wren Companion 0.1.1

Wren Companion `0.1.1` reduces browser identity data in the local authentication handshake.

- Companion no longer sends the browser name or runtime extension UUID.
- Protocol-3 pairing retains the signed installation ID and separate control and page P-256 keys.
- Companion has no technical or interaction analytics, telemetry, advertising, cloud account, remote code, or developer-operated data service.
- Use Companion `0.1.1` with Wren `0.1.2` or later. Check the bundled compatibility file for the minimum desktop commit.

[Download Wren Companion 0.1.1](https://github.com/jorphex/wren-companion/releases/tag/v0.1.1). Use the Chrome archive for Chrome or Brave, and the Firefox archive for Firefox. Verify the archive, checksum, and compatibility file on the GitHub release page before installation.

## Wren 0.1.1

Wren `0.1.1` was not published. Wren `0.1.2` supersedes it and includes its intended changes plus Chromium sandbox enforcement.

## Wren 0.1.0 and Wren Companion 0.1.0

Released August 17, 2026.

### Wren 0.1.0

- Added transaction, message, typed-data, permit, and permission review in the desktop wallet.
- Added hardware, encrypted software, and watch-only accounts with account, method, chain, and origin permissions.
- Added separate network routes for each connected application.
- Added local contacts, Frame profile import, and the curated Yearn Earn integration.

[Download Wren 0.1.0](https://github.com/jorphex/wren/releases/tag/v0.1.0).

### Wren Companion 0.1.0

- Added Chrome and Firefox packages with EIP-1193 and EIP-6963 discovery.
- Added six-digit pairing and authenticated reconnects.

[Download Wren Companion 0.1.0](https://github.com/jorphex/wren-companion/releases/tag/v0.1.0).
