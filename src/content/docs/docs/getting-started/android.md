---
title: Install Wren on Android
description: Verify and install the Wren Mobile 0.1.0 APK for Android arm64.
sidebar:
  label: Install Wren on Android
---

Wren Mobile `0.1.0` supports Android `arm64-v8a`. iOS is not included in this release.

:::caution[Before you begin]

Wren Mobile has no independent security audit. Start with a small test account. Back up your recovery phrase before using valuable assets.

:::

## Download and verify

1. Open the official [Wren Mobile 0.1.0 release](https://github.com/jorphex/wren-mobile/releases/tag/v0.1.0).
2. Download `Wren-0.1.0-android-arm64.apk` and `SHA256SUMS` from that release.
3. Compare the APK's SHA-256 hash with its entry in `SHA256SUMS`. Stop if the hashes differ. The release also lists the signing certificate fingerprint.
4. After verification, open the APK and follow Android's installation prompts.

## Set up an account

Follow the app's account setup to create or import a local account, or add a watch-only address. Back up a new recovery phrase when prompted. Never enter recovery phrases or private keys in a dapp or Companion.

Wren Mobile supports transaction and signature review, Send, Receive, Approvals, Activity, contacts, custom networks, and Yearn Earn flows. Use WalletConnect v2 to connect dapps. Review the account, network, and request before approval.

Mobile and desktop run independently. They do not pair, sync, or share profiles. Mobile does not use Wren Companion or the desktop local provider.

The release candidate passed automated checks and physical-device tests for onboarding, account creation and import, Send, and WalletConnect signing. See the [release test record](https://github.com/jorphex/wren-mobile/releases/tag/v0.1.0) for details.
