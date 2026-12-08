---
title: Wren documentation
description: Install Wren, connect browser apps, and manage accounts, networks, and signing.
sidebar:
  label: Overview
  order: 1
---

Wren desktop is an EVM wallet and signing firewall for browser dapps and native apps. It manages account permissions, network routes, request review, signing, and transaction submission.

Wren Companion connects browser dapps to Wren on the same computer. Companion carries requests. It does not hold wallet keys or sign wallet requests.

Wren Mobile is a separate Android wallet. It uses WalletConnect and does not pair, sync, or share profiles with desktop. Except for the [Android guide](/docs/getting-started/android/), these pages cover desktop and Companion.

:::caution[Security status]

Wren desktop `0.1.16`, Wren Mobile `0.1.0` for Android arm64, and Companion `0.1.3` are published. Wren has no independent security audit. Linux x64 is the qualified desktop target. Windows x64 is an unsigned, unqualified preview. macOS x64 and arm64 are ad-hoc signed, unnotarized, and unqualified previews. Use test accounts with no valuable assets while you evaluate Wren.

:::

## Start with your task

Choose a guide for your next task:

- [Read the release notes](/docs/release-notes/) before an update.
- [Install Wren on Android](/docs/getting-started/android/). iOS is not included in this release.
- [Install Wren desktop](/docs/getting-started/install/). Verify the package before you run it.
- [Complete Wren onboarding](/docs/getting-started/onboarding/) with a test or watch-only account.
- [Install and pair Wren Companion](/docs/getting-started/companion/) for browser dapps. Compare the six-digit pairing code before you accept.
- [Import a Frame profile](/docs/getting-started/install/#import-a-frame-profile) to copy an existing profile once. Wren does not read Frame's live profile by default.

Native apps that support Wren's local provider do not need Companion. Companion `0.1.3` needs Wren `0.1.11` or a later compatible build. Update the extension separately.

After setup, use **Control center** to manage [accounts](/docs/use-wren/accounts/), [networks](/docs/use-wren/networks/), [activity](/docs/use-wren/activity/), [tokens](/docs/use-wren/tokens/), [Earn](/docs/use-wren/earn/), and [settings](/docs/use-wren/settings/).

## What makes Wren different

Browser and native apps use the same desktop review. Each app has its own permitted accounts and network route. There is no wallet-wide network switch.

Wren reviews supported transactions, messages, typed data, permits, and permissions before signing. Simulation and decoded details are evidence, not guarantees.

Wren supports hardware signers, encrypted local wallets, and watch-only accounts. A watch-only account can inspect data but cannot sign.

![Browser dapps use Companion. Native apps connect directly. Wren reviews requests, asks the signer to sign, and submits approved transactions through the RPC.](../../../assets/docs/wren-request-flow.svg)

Read [Wren features and boundaries](/docs/features/) for contract tools, Activity, privacy, and support limits.

## Safety baseline

Use the official [Wren releases](https://github.com/jorphex/wren/releases), [Chrome Web Store listing](https://chromewebstore.google.com/detail/wren-companion/ifimccfajfbgligbhcgfapdagpnfkbhn), or [Firefox Add-ons listing](https://addons.mozilla.org/en-US/firefox/addon/wren-companion/). Verified local extension archives are on the [Companion release page](https://github.com/jorphex/wren-companion/releases).

Before use, complete these checks:

- Verify release checksums and GitHub artifact attestations.
- Enter recovery phrases and private keys only in Wren's account setup. Never enter them in Companion or a dapp.
- Review the app, account, network, and request details before approval. Verify hardware-device addresses when the signer supports address display.
- [Export an encrypted backup](/docs/use-wren/settings/#export-an-encrypted-backup) and test restoration with non-valuable accounts. Keep the backup separate from this computer.

Report suspected vulnerabilities through the [Wren security policy](https://github.com/jorphex/wren/blob/main/SECURITY.md) or [Companion security policy](https://github.com/jorphex/wren-companion/blob/main/SECURITY.md). Do not use a public issue.

## Authoritative technical details

The product repositories define protocol behavior and test coverage:

- [Signer and platform support](https://github.com/jorphex/wren/blob/main/HARDWARE_SUPPORT.md)
- [RPC compatibility](https://github.com/jorphex/wren/blob/main/RPC_COMPATIBILITY.md)
- [Supported Ethereum standards](https://github.com/jorphex/wren/blob/main/SUPPORTED_EIPS.md)
- [Advanced execution boundaries](https://github.com/jorphex/wren/blob/main/EXECUTION_BOUNDARIES.md)
- [Companion privacy policy](https://github.com/jorphex/wren-companion/blob/main/PRIVACY.md)
