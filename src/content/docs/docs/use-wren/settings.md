---
title: Settings
description: Find Wren desktop behavior, signer, connection, recovery, and profile controls.
sidebar:
  label: Settings
  order: 5
---

Open **Control center** → **Settings** to find these groups:

| Group | Controls |
| --- | --- |
| **General** | Desktop behavior, Accounts and signing, About |
| **Privacy** | Recent-recipient history and External services |
| **Connections** | Browser companions and local applications, shown after pairing |
| **Security** | Recovery and Software signers |
| **Advanced** | Contract verification and Token discovery |

## Desktop behavior

| Control | Action |
| --- | --- |
| **Wallet shortcut** | Select **Edit** to change the shortcut that shows or hides Wren. Use **Enable wallet shortcut** to turn it on or off. |
| **Interface scale** | Select **100%**, **125%**, or **150%**. Wren can reduce the effective scale to fit the display. |
| **Auto-hide** | Hide Wren when it loses focus. |
| **Wallet activity notifications** | Show account, network, origin, and short transaction details while Wren is hidden. |
| **Run on startup** | Start Wren when you sign in. |
| **Reveal from screen edge** | Show Wren when the pointer rests at the selected display edge. |
| **Wallet side** | Select **Right** or **Left** for the edge that reveals Wren and the side where it appears. |
| **Display gas in menu bar** | On macOS builds, show the mainnet gas price in the menu bar. macOS is not a qualified release target. |

Notifications require operating-system support, a hidden Wren window, and an enabled setting. They show the account name or shortened address, network, and known origin. Mined alerts include a short transaction hash. Pending alerts include elapsed time. Watch-only and external activity have identifying labels. Select a notification to open its Activity details.

## External services

Open **Settings** → **Privacy** → **External services**.

- Turn off **Allow external services** to pause optional requests. Wren keeps your individual choices for later.
- To pause one feature, leave the main switch on and turn off that feature's toggle.

The controls cover prices, artwork, contract lookups and publication, Earn data, Privacy Pools, IPFS token metadata, off-chain ENS, Alchemy, and update checks. Configured RPCs and signer connections, including Trezor Suite Desktop, stay connected.

With Earn data off, existing positions and exits remain available through pinned vaults and RPC reads. New deposits and staking need fresh catalog data. Privacy Pools recovery uses cached proof files. See [Privacy Pools limits](/docs/features/#privacy-pools).

## Accounts and signing

These controls change account display and signer paths:

- **Show account name with ENS** shows the local account name when ENS resolves.
- **Trezor derivation** offers **Standard**, **Legacy**, and **Testnet**.
- **Ledger derivation** offers **Live**, **Legacy**, **Standard**, and **Testnet**.
- **Ledger Live accounts** appears when **Ledger derivation** is **Live**. Select **5**, **10**, **20**, or **40** accounts.
- **Lattice derivation** offers **Standard**, **Legacy**, and **Live**.
- **Lattice accounts** offers **5**, **10**, **20**, or **40** accounts.
- **Lattice relay** uses **Default** or **Custom**. Enter a value in **Custom Lattice relay** when **Custom** is selected.
- **Lock hot signers when** relocks hot signers on **Close** or **Quit**.

After you change a derivation option, check the displayed account and address before you approve a request or sign.

## Software signers

Linux and Windows x64 offer optional device protection for software signer files. The signer password remains required. macOS provides password protection only.

Before changing device protection, export an encrypted backup. A protected profile depends on its Linux keychain or Windows user. To move signers to another computer or user, restore a backup rather than copying the live profile.

**Security** → **Software signers** offers enable, remove, and retry controls when the operating-system credential store is available. Removal requires confirmation.

## Browser companions

Each paired browser appears as **Paired companion** with its pairing fingerprint.

1. Find the browser entry under **Browser companions**.
2. Select **Revoke**.
3. Select **Revoke pairing**.

Revocation disconnects that Companion pairing. A new pairing code is required to connect it again. See [Install and pair Wren Companion](/docs/getting-started/companion/) for the pairing boundary.

## Local connections

Each paired local application appears as **Local app** with a shortened **Connection ID**.

- Select **Copy full connection ID** when the application needs the complete identifier.
- Select **Revoke**, then **Confirm revoke**, to disconnect the application.

Revocation removes the local application's access, pending requests, and subscriptions. The application must pair again with a matching code to reconnect.

## Token lookup

**Settings** → **Advanced** → **Token discovery** stores an optional **Alchemy API key** for [Find tokens](/docs/use-wren/tokens/#look-up-tokens-with-alchemy) on Base and Robinhood Chain.

Secure storage is required. If the key is unavailable, restart Wren and allow Keychain access.

1. Enter your key in **Alchemy API key**. Use 16 to 128 letters, numbers, underscores, or hyphens.
2. Select **Save key**.

Use **Replace key** to change it or **Remove key** to delete it. Wren protects saved Alchemy and Etherscan keys with the operating-system credential store. macOS uses Keychain. Physical testing of Keychain access after an app update remains pending.

Profile backups exclude API keys. Enter them again after a restore.

## Contract verification

The **Etherscan API key** is optional. Wren uses it only for direct Etherscan V2 source publication when Sourcify forwarding is unavailable. Sourcify publication does not require this key.

Secure credential storage is required. Without it, Wren does not accept a key.

1. Enter 16 to 128 letters, numbers, underscores, or hyphens.
2. Select **Save**.

**Replace** changes a saved key. **Remove** deletes it. Backups exclude the key, so enter it again after a restore.

## Export an encrypted backup

Wren cannot recover the backup password. Test the backup with non-valuable accounts before you rely on it.

The export includes accounts, names, networks, contacts, permissions, settings, and signer records. It leaves out live balances, rates, pending requests, and the Activity transaction-reference ledger.

1. Under **Security** → **Recovery**, select **Export backup**.
2. Enter a new **Backup password** with at least eight characters. Prefer a longer, unique password.
3. Enter the same value in **Confirm password**.
4. Select **Choose save location**.
5. Save the encrypted file separately from the computer that runs Wren.

## Restore an encrypted backup

Restore replaces the current profile. It does not merge profiles. Stop if the file or password is not the one you expect.

1. Under **Security** → **Recovery**, select **Restore backup**.
2. Enter the backup **Backup password**.
3. Select **Choose backup to inspect**.
4. Check the backup format, creation time, and signer record count.
5. Select **Replace this Wren profile** only when the inspected backup is the one you want.
6. Check the confirmation, then select **Replace and restart**.

Wren restarts to replace the profile. If replacement fails, Wren keeps the current profile.

## About and reset

**General** → **About** has these controls:

- Select the **Instance ID** to copy it.
- Check the Wren version.
- Select **View License** to read the license.

**Reset Wren** removes local accounts, signers, networks, contacts, custom tokens, permissions, and settings. You cannot undo it. Before selecting **Reset Wren** in the confirmation dialog, check account access and your backup.
