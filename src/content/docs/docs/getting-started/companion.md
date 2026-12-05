---
title: Install and pair Wren Companion
description: Install Wren Companion for Chrome, Brave, or Firefox and pair it securely with Wren desktop.
sidebar:
  label: Pair the browser companion
  order: 4
---

Pair Companion with Wren on the same computer, then connect a browser dapp.

Companion is not a wallet or signer. It does not need your recovery phrase, private key, keystore password, or hardware-wallet PIN.

:::caution[Verify the release]

Install Companion from the official Chrome Web Store or Firefox Add-ons listing below. For a local installation, use the official GitHub release. Verify the archive, checksum, compatibility metadata, and GitHub artifact attestation.

:::

## Before you begin

Complete these checks before installation:

- [Install Wren 0.1.15](/docs/getting-started/install/), or a later compatible desktop release, and keep Wren running.
- Use a current Chrome, Brave, or Firefox browser.
- Use a disposable browser profile and a test-only wallet account for the first connection.
- Remove or disable any other extension that claims to be Wren. Do not pair an unofficial archive.

Companion `0.1.3` needs Wren `0.1.11` or a later compatible build. Update the extension separately from the desktop. Both browser stores offer Companion `0.1.3`.

## Install from the Chrome Web Store

1. Open [Wren Companion in the Chrome Web Store](https://chromewebstore.google.com/detail/wren-companion/ifimccfajfbgligbhcgfapdagpnfkbhn).
2. Install the extension in Chrome or Brave.
3. Confirm the browser prompt.
4. To keep Companion within reach, pin it to the toolbar.

Continue with [Compare the pairing code](#compare-the-pairing-code).

## Install from Firefox Add-ons

1. Open [Wren Companion on Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/wren-companion/).
2. Select **Add to Firefox**.
3. Confirm the browser prompt.
4. Open Companion from the toolbar or extensions menu.

Continue with [Compare the pairing code](#compare-the-pairing-code).

## Use a release archive

Open the [Wren Companion `v0.1.3` release](https://github.com/jorphex/wren-companion/releases/tag/v0.1.3). Download the package for your browser and the verification files:

- `wren-companion-0.1.3-chrome.zip` for Chrome or Brave, or `wren-companion-0.1.3-firefox.zip` for Firefox;
- `wren-companion-0.1.3-compatibility.json`;
- `SHA256SUMS` from the same release.

Calculate the archive hash:

```bash
sha256sum wren-companion-0.1.3-chrome.zip
```

On Windows, calculate the same hash in PowerShell:

```powershell
(Get-FileHash -Algorithm SHA256 '.\wren-companion-0.1.3-chrome.zip').Hash.ToLowerInvariant()
```

Use the Firefox filename instead when installing for Firefox. The calculated hash must exactly match the archive's entry in `SHA256SUMS`. Also verify the GitHub artifact attestation.

Check the compatibility file for these values:

- Companion `0.1.3` and your archive filename.
- Pairing protocol 3.
- The official Wren repository, `main` branch, and minimum desktop commit.

Your desktop commit must be the listed commit or a later commit on that branch. Wren `0.1.15` meets this requirement.

Stop if the archive, checksum, compatibility metadata, repository, or attested source does not match.

Extract the ZIP into its own directory. Chrome and Firefox packages have different background manifests and are not interchangeable.

### Load the Chrome archive locally

1. Open `chrome://extensions` in Chrome or `brave://extensions` in Brave.
2. Enable **Developer mode**.
3. Select **Load unpacked**.
4. Choose the directory where you extracted the Chrome archive.
5. To keep Companion within reach, pin it to the toolbar.

### Load the Firefox archive temporarily

1. Open `about:debugging#/runtime/this-firefox`.
2. Select **Load Temporary Add-on**.
3. Choose `manifest.json` inside the extracted Firefox archive.

## Compare the pairing code

:::danger

Never approve an unexpected pairing request. Matching codes authenticate the two installations. They do not make a compromised computer or browser profile safe.

:::

1. Start Wren desktop if it is not already running.
2. Open Wren Companion from the browser toolbar.
3. Wait for Companion to display **Pair this Companion** and a six-digit code.
4. Find the connection request in Wren desktop. It shows a six-digit code and the extension origin.
5. Compare all six digits. If they differ, select **Decline**. Remove the extension and verify its source again.
6. If they match and you initiated this installation, select **Accept** in Wren.

Companion saves this Wren installation identity. Reconnects to the same identity do not require another code comparison.

## Connect a browser dapp

1. Open a dapp using your disposable browser profile.
2. Select Wren from the wallet choices. Dapps that support EIP-6963 should discover it by name.
3. Review the connection request in Wren desktop.
4. Check the requesting site, permitted account, and network.
5. Approve only if those details are correct.

Each dapp receives only the accounts and networks you permit. If a dapp does not specify a network, Companion lets you choose. Check that network in Wren before approval.

## Resolve common pairing states

**Wren is unavailable**

Start Wren desktop. Reopen Companion after Wren is running.

**Update Wren**

The installed Companion requires a newer compatible desktop build. Do not bypass the warning. Verify and install a supported Wren release, then select **Reconnect**.

**Wren identity changed**

Companion no longer recognizes Wren's identity. Reset pairing only if you expected the profile or installation identity to change. A reset creates a new Companion key and requires another code comparison.

**Pairing failed**

Keep Wren running and retry once. If it fails again, verify that desktop and Companion versions satisfy the published compatibility metadata before resetting either side.

## Revoke or reset pairing

To revoke access in Wren:

1. Open **Control center** → **Settings** → **Connections**.
2. Find the browser under **Browser companions**.
3. Select **Revoke**.
4. Select **Revoke pairing**.

To replace the local pairing identity, open Companion. Select **Reset pairing** twice to confirm. Compare the new six-digit code before accepting the request in Wren.

Removing the extension also removes its browser-local pairing key. It does not remove accounts or signers from Wren desktop.

For data use and trust limits, read the Companion [security policy](https://github.com/jorphex/wren-companion/blob/main/SECURITY.md) and [privacy policy](https://github.com/jorphex/wren-companion/blob/main/PRIVACY.md).
