---
title: Manage accounts and addresses
description: Add, select, review, and remove Wren accounts, signer records, and app access.
sidebar:
  label: Accounts and addresses
  order: 1
---

Open **Control center** → **Accounts** to manage accounts and signers. A signer can provide several addresses. Add each address as an account before use.

:::caution[Security status]

Wren `0.1.14` has no independent security audit. Use test accounts with no valuable assets while you evaluate it. Review the current [signer and platform support](https://github.com/jorphex/wren/blob/main/HARDWARE_SUPPORT.md) before you rely on a hardware signer.

:::

## Add an account

1. Open the wallet account selector.
2. Select **Add account**.
3. Select an option under **Choose an account type**.

**Control center** → **Accounts** also provides direct **Derive new**, **Watch**, and **Import** actions.

Enter recovery phrases, private keys, and keystore passwords only in the Wren account setup. Never enter them in Wren Companion or a dapp page.

Choose an account type:

| Group | Option | Setup action |
| --- | --- | --- |
| Hardware devices | **GridPlus Lattice1** | Set **Device name**. Select **Next**. Enter the device ID in **Enter device ID**. Select **Create**. When prompted, enter the code shown on the Lattice. |
| Hardware devices | **Ledger device** | Connect and unlock the Ledger. Wren then shows its available addresses. |
| Hardware devices | **Trezor device** | Open Suite Desktop on the same computer. Select **Connect with Suite** in Wren. Allow Wren in Suite. Select the wallet. |
| Create new | **Recovery phrase** | Create a password. Save the 12 words shown once. Enter the requested words to confirm the backup. |
| Create new | **Private key** under **Advanced** | Create a password. Reveal or copy the key shown once. Save it. Enter it again to confirm the backup. |
| Import existing | **Recovery phrase** | Enter the **Recovery phrase**, then select **Next**, **Continue**, and **Create** at the password steps. |
| Import existing | **Private key** | Enter the **Private key**, then select **Next**, **Continue**, and **Create** at the password steps. |
| Import existing | **Keystore file (JSON)** | Select **Choose keystore JSON file**. Enter the keystore password. Complete the password steps. |
| Watch-only | **Watch account** | Enter an address or ENS name in **Enter an address or ENS name**. Select **Create**. |

Local account setup uses **Create Password** and **Confirm Password**. Use at least eight characters. Wren requires confirmation for an easy-to-guess password. The password protects this profile's local signer. Wren cannot recover it.

Wren generates new wallets with the operating system's secure random generator. It shows the secret only during setup. Finish backup confirmation before leaving. Leaving early removes the unfinished wallet data.

Wren clears a copied secret after one minute if the clipboard is unchanged. Clipboard history or another program may retain the secret.

### Connect a Trezor

1. Open Trezor Suite Desktop.
2. Connect the device.
3. In Wren, select **Add account** → **Trezor device** → **Connect with Suite**.
4. Allow Wren in Suite.
5. Select the wallet.

For signing, review the request in Wren. Continue in Suite, then approve on the device.

Saved accounts stay in Wren. After a restart, select **Connect with Suite** in the signer details to load them again. Each passphrase wallet has its own signer. A changed address path needs a new connection.

Suite handles device selection, PIN, passphrase, pairing, and device confirmation. Do not enter these in Companion or a dapp. See the [Trezor connection guide](https://github.com/jorphex/wren/blob/v0.1.14/TREZOR_SUITE.md) for details and [signer support](https://github.com/jorphex/wren/blob/v0.1.14/HARDWARE_SUPPORT.md) for test limits.

### Add a signer address

Open the hardware or local signer card to show **Available accounts**.

1. Check the address on the hardware device when the device supports address display.
2. Select an address under **Available accounts** to add it to Wren.
3. Select the address again to remove the account record from Wren.

A check mark identifies an address already added as an account. Removing the account record leaves funds and the signer address unchanged. You can add it again from **Available accounts**.

For a watch-only account, Wren can read balances and activity when its network is available. A watch-only account cannot sign.

## Select and identify an account

1. Select the current account name.
2. Select an account from **Choose an account**.

Wren displays the account name and a shortened address. Use **Filter accounts** when the list is long.

To manage the current account, use the controls next to its address:

- Select **Copy address** to copy the full checksummed address.
- Select **Receive** to show the QR code and full address. Select **Copy address** to copy it. Select outside the panel to close it.
- Select **Update account name**. Edit **Account name**. Press Enter or leave the field to save.

You can also open the account **Settings**, edit **Account name**, and select **Save name**. A local name stays separate from an ENS name.

Wren may display an ENS name in place of the local name when ENS data is available. Verify the full address before you send or approve a request.

## Manage token approvals

1. Select an account in the wallet.
2. Open **Approvals** below the balance card and **Receive** and **Send** buttons.
3. Select **Refresh** to check allowances through the configured RPC.
4. Select **Revoke** for an allowance you want to remove.
5. Review and sign the revocation transaction. Wren checks the resulting permission after execution.

The list includes Wren submissions and observed standard approval events. **Refresh** checks ERC-20 allowances, ERC-721 token approvals, and ERC-721 or ERC-1155 operator permissions through your RPC.

On supported networks, it also shows standing Permit2 allowances. Wren checks the app's limit, expiry, and the token's approval to Permit2. **Revoke** clears the chosen app's allowance for that token.

An approval event can identify a permission created by a mined permit. Unused permit signatures have separate nonce and expiry rules. The list is not a complete permission history.

### Find older approvals

1. In **Approvals**, open **Find older approvals**.
2. Select the **Network**.
3. To narrow the search, enter **Token or NFT contract (optional)**.
4. To start earlier, enter **End at block (optional)**.
5. Select **Scan recent blocks**, or **Scan blocks** when you entered a block number.
6. Select **Scan older blocks** to page backward, or **Retry scan** after an incomplete result.

A scan checks up to 20 finalized blocks across contracts, or up to 1,000 blocks for one contract. Searches use your network's RPC and keep verified matches from partial results.

Records stay on this device for up to one year, with a limit of 500. Profile backups exclude these records. **Forget observed approvals** clears the list without changing onchain allowances.

## Manage app access

Permissions are stored per account, not for the whole profile.

Open **Control center** → **Connected apps** to find accounts with app access.

1. Select the account.
2. Find **Apps with access** in the account view.
3. Check the origin shown for each app.
4. Select **Revoke access**, then select **Confirm revoke**.
5. To remove every listed permission, select **View all app access**, then select **Revoke all app access**.

Revocation affects future requests for that account. It does not delete the account or its signer. Review the app's network route separately in [Manage networks](/docs/use-wren/networks/).

## Unlock or remove a signer

An imported local signer can be locked while its account remains visible.

Selecting a locked account opens the required password, device PIN, passphrase, or reconnect prompt. Ready software and watch-only accounts switch directly. Ready hardware accounts open signer management.

1. Open **Control center** → **Accounts**.
2. Select the signer card.
3. Enter the signer password when Wren shows **Software signer locked**.
4. Select **Unlock**.

To remove one account, open that account's **Settings** module and select **Remove account**. Read the confirmation, then select **Confirm removal**. Wren removes the account record from this profile. Funds remain onchain.

Removing a signer also removes its accounts from this profile. Funds, hardware, and recovery material remain unchanged. Before removal, check that you have the required recovery material.

1. Open the signer card.
2. Select **Remove signer**.
3. Read **Remove signer?**.
4. Select **Remove signer** to confirm.

If you must change derivation settings, use [Settings](/docs/use-wren/settings/) → **General** → **Accounts and signing**. Check each displayed address after the change.
