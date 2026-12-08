---
title: Install and start Wren desktop
description: Verify and install Wren on Linux x64, or evaluate Windows and macOS previews, then complete first launch and add a test account.
sidebar:
  label: Install Wren desktop
  order: 2
---

Install a verified package, then add a test account. Linux x64 is the qualified desktop target. Windows x64 and macOS x64 and arm64 are unqualified previews.

:::caution[Verify the release]

Download Wren `0.1.16` from the official release. Before you run a package, verify its checksum and GitHub build and software bill of materials (SBOM) attestations. The Linux packages and Windows preview are unsigned. The macOS previews are ad-hoc signed and unnotarized. Checksums and attestations do not create a trusted Windows or Apple publisher.

:::

## Before you begin

Before installation, you need these items:

- a Linux x64 system for the qualified release, a Windows x64 system for the unsigned preview, or an Intel or Apple Silicon Mac for an unnotarized preview;
- a terminal or PowerShell and permission to install or run local applications;
- a test account that holds no valuable assets, or an address to add as watch-only;
- an optional supported hardware wallet. Trezor requires Suite Desktop on the same computer.

Before using hardware, review [signer and platform support](https://github.com/jorphex/wren/blob/main/HARDWARE_SUPPORT.md). Trezor Suite connection, signing, and reconnect were user-tested on an earlier `0.1.13` build. Full physical qualification remains pending. Lattice1 has user-test evidence from `0.1.12`. Ledger has automated coverage but has not been physically requalified. [Connect a Trezor](/docs/use-wren/accounts/#connect-a-trezor) explains Suite setup.

To reuse a Frame profile, follow [Import a Frame profile](#import-a-frame-profile) before first launch. Import works only before Wren creates its profile.

## Download and verify Wren

Open the [Wren `v0.1.16` release](https://github.com/jorphex/wren/releases/tag/v0.1.16) and download:

- `Wren-0.1.16.AppImage` for a portable Linux application;
- `wren_0.1.16_amd64.deb` for a Linux system installation;
- `Wren-Setup-0.1.16-unsigned-x64.exe` for the Windows x64 preview;
- `Wren-0.1.16-macos-arm64-unnotarized.dmg` for Apple Silicon;
- `Wren-0.1.16-macos-x64-unnotarized.dmg` for an Intel Mac; and
- `SHA256SUMS` from the same release.

### Verify a Linux package

Keep the package and checksum file in the same directory. Calculate the package hash:

```bash
sha256sum Wren-0.1.16.AppImage
```

For the deb package, use:

```bash
sha256sum wren_0.1.16_amd64.deb
```

The calculated hash must exactly match that package's entry in `SHA256SUMS`. Also inspect the GitHub artifact attestation attached to the release. Stop if a name, hash, release version, repository, or attested source commit does not match.

An installation prompt does not verify the unsigned package.

### Verify the Windows preview

Keep `Wren-Setup-0.1.16-unsigned-x64.exe` and `SHA256SUMS` in the same directory. Open PowerShell in that directory and run:

```powershell
$Installer = Get-Item '.\Wren-Setup-0.1.16-unsigned-x64.exe'
$Expected = (Get-Content '.\SHA256SUMS' | Where-Object { $_ -like "*  $($Installer.Name)" }).Split()[0]
$Actual = (Get-FileHash -Algorithm SHA256 $Installer).Hash.ToLowerInvariant()
if ($Actual -ne $Expected) { throw 'Checksum does not match' }
Write-Host 'Checksum matches'
```

Also inspect the GitHub artifact attestation. Stop if the filename, hash, release version, repository, or attested source commit does not match.

### Verify a macOS preview

Keep the matching DMG and `SHA256SUMS` in the same directory. For Apple Silicon, open Terminal in that directory and run:

```bash
file='Wren-0.1.16-macos-arm64-unnotarized.dmg'
grep "  $file$" SHA256SUMS | shasum -a 256 --check
```

Use `Wren-0.1.16-macos-x64-unnotarized.dmg` as `file` on an Intel Mac. The result must show `OK`. Also inspect the GitHub build and SBOM attestations. Stop if the filename, checksum, release version, repository, or attested source commit does not match.

## Run the AppImage

Make the AppImage executable, then run it:

```bash
chmod +x Wren-0.1.16.AppImage
./Wren-0.1.16.AppImage
```

Keep the AppImage in a directory you control.

## Install the deb package

Install the package using `apt`:

```bash
sudo apt install ./wren_0.1.16_amd64.deb
```

Launch Wren from your desktop application menu after installation.

## Install the Windows x64 preview

`Wren-Setup-0.1.16-unsigned-x64.exe` is intentionally unsigned. Windows may report an unknown publisher or show Microsoft Defender SmartScreen. The absence of a warning does not make the installer trusted.

After verification, run the installer if you accept the preview limits. It installs Wren for the current user and opens Wren without a setup wizard. Windows x64 has native package checks but is not platform-qualified. The [Windows preview checklist](https://github.com/jorphex/wren/blob/main/WINDOWS_RELEASE_QUALIFICATION.md) records test coverage.

## Install a macOS preview

The Intel and Apple Silicon previews are ad-hoc signed, unnotarized, and unqualified. They have no trusted Apple publisher. Physical qualification is pending. Wren does not provide automatic updates for these previews.

1. Open the verified DMG.
2. Drag **Wren** to **Applications**.
3. Try to open Wren once. macOS should block the unidentified, unnotarized application.
4. Open **System Settings** → **Privacy & Security** and find **Security**.
5. Select **Open Anyway** for Wren.
6. Verify that the application name is Wren.
7. Authenticate and confirm **Open**.

Do not disable Gatekeeper or remove quarantine attributes globally. Download and verify each update. On macOS, software signers have password protection only. Start with a disposable account and test funds.

## Import a Frame profile

Skip this section if you are starting with a new Wren profile. The commands and profile path below apply to the Linux packages.

Wren does not read or share Frame's active profile by default. Its import makes a one-time private copy and leaves the Frame profile unchanged.

1. Close both Frame and Wren.
2. Back up `~/.config/frame`. Keep the backup until you verify the imported accounts and settings.
3. Before launching Wren normally, run the appropriate import command.

For the AppImage:

```bash
./Wren-0.1.16.AppImage --import-frame-profile
```

For the installed deb:

```bash
/opt/Wren/wren --import-frame-profile
```

Wren copies only validated `config.json` and encrypted signer files. It rejects the import if Frame is active, the source is malformed, or a Wren profile exists. Keep the original profile and backup until you check the imported result.

## Complete first launch

Select **Get started** on the welcome screen. Then follow [Complete Wren onboarding](/docs/getting-started/onboarding/).

The tutorial helps you set the wallet shortcut, enable networks, add an account, and understand Companion. Select **Open Wren** to finish the tutorial. Read the release-status notice, then select **Done** to open account setup.

## Add a first test account

Open the wallet account selector. Select **Add account**. Wren offers these account types:

- hardware accounts using Ledger, Trezor, or GridPlus Lattice1;
- new encrypted local accounts with a generated 12-word recovery phrase or Ethereum private key;
- imported encrypted local accounts from a recovery phrase, private key, or keystore file;
- a watch-only address that cannot sign.

For a first evaluation, use a watch-only address or a test-only signer with no valuable assets. If you connect hardware, unlock the device and verify the address shown on the device before using it.

:::danger

Enter recovery phrases and private keys only in Wren account setup. For a hardware-wallet PIN, use the device or its trusted connection prompt. Trezor uses Suite Desktop. Never enter these secrets in Companion or a dapp.

:::

## Back up the profile

1. Open **Settings** → **Security** → **Recovery**.
2. Select **Export backup**.
3. Choose a unique password of at least eight characters. Prefer a longer password.
4. Save the encrypted file separately from the computer running Wren.

Wren cannot recover the backup password. [Test restoration](/docs/use-wren/settings/#restore-an-encrypted-backup) with non-valuable accounts before you rely on the backup.

Wren is now ready for local tools. To use browser dapps, continue with [Install and pair Wren Companion](/docs/getting-started/companion/).
