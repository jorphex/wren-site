---
title: Review Activity
description: Review Wren Activity details, on-chain evidence, retention, and clearing behavior.
sidebar:
  label: Activity
  order: 2
---

Each account has an **Activity** section. It records wallet requests and supported activity from outside Wren.

## Monitor account activity

Wren tracks direct transactions and standard token transfers for saved addresses on enabled, connected networks. Activity with no known submitting app shows **Observed on** followed by the network. Common approvals, deposits, and withdrawals have short action names.

Monitoring starts at the current chain position and runs while Wren is open. Wren saves progress and resumes after reconnects and restarts. It checks for duplicates and recovers from chain reorganizations. Use **Find earlier activity** for older records. Internal calls require RPC traces. Sampled RPCs lacked that evidence.

Notifications can appear while Wren is hidden. They show the account name or shortened address, network, known origin, and short transaction details. Selecting an alert opens Activity details. To turn them off, disable **Settings** → **General** → **Wallet activity notifications**.

## Find earlier activity

1. Select an account and open its full **Activity** view.
2. Open **Find earlier activity**.
3. Select the **Network**.
4. To start at a specific block, enter **End at block (optional)**.
5. Select **Scan recent blocks**, or **Scan blocks** when you entered a block number.
6. Select **Scan older blocks** to page backward.

Each scan checks up to 20 finalized blocks through the network's RPC. Partial results keep verified matches. **Retry scan** repeats an incomplete scan. Historical scans do not send notifications and use the usual 90-day retention.

## Open Activity details

1. Select an account in the wallet.
2. Select an Activity row, or select **View all activity** first.
3. Check the type, result, app, network, account, and exact times.

For transactions, Wallet Calls, and EIP-7702 revocations, Wren retrieves available details from the configured RPC. It recovers supported methods and transfers from transaction data and confirmed receipts. Local calldata decoding is available when remote metadata is slow or unavailable. Wrapped-native deposits and withdrawals show the related asset changes.

Wren checks the retained transaction hash, sending account, and canonical block when available. Details can show the native value, recipient or contract, call data, and explorer links. Wren labels partial or unavailable evidence instead of guessing.

The lookup goes directly to the configured RPC.

## Understand retention

Wren keeps Activity for 90 days. Its local ledger stores only the record ID, account, origin, chain, submitted hashes, and an optional canonical block reference.

The ledger does not keep fetched transaction bodies, calldata, opaque decoded bytes, recipients, or amounts. Wren does not include it in interface state or profile backups.

## Clear Activity

Clearing removes Activity for every account and local outbound-address memory. You cannot undo it. Prior-use and lookalike warnings can be unavailable until you submit new transactions.

1. Select **View all activity**.
2. Select **Clear activity**.
3. Read the warning, then select **Clear history**.

Repeated observations of the same transaction, including a replacement, do not recreate the row. A newer pending or final update can appear again.
