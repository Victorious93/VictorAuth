<p align="center">
  <img src="metadata/en-US/images/icon.png" width="140" alt="VictorAuth icon">
</p>

<h1 align="center">VictorAuth</h1>

<p align="center"><b>A private 2FA authenticator for Android. Part of the Victorious fleet.</b></p>

<p align="center">
  <a href="https://github.com/Victorious93/VictorAuth/actions/workflows/build-app-workflow.yaml"><img alt="Build" src="https://github.com/Victorious93/VictorAuth/actions/workflows/build-app-workflow.yaml/badge.svg?branch=master"></a>
  <img alt="License: GPLv3" src="https://img.shields.io/badge/license-GPLv3-00E5FF">
  <img alt="Android 6.0+" src="https://img.shields.io/badge/Android-6.0%2B-FF2BD6">
</p>

---

## What it is

VictorAuth is Don Victor's own authenticator app. It makes one-time login codes (TOTP and HOTP) for your accounts, keeps them in an encrypted vault on your phone, and works with no account and no cloud.

It is a fork of **[Aegis Authenticator](https://github.com/beemdevelopment/Aegis)** by Beem Development, made into a Victorious fleet app. Aegis does all the hard security work. VictorAuth adds the Victorious look and its own app id.

## What is different from Aegis

| | Aegis | VictorAuth |
|---|---|---|
| App name | Aegis | **VictorAuth** |
| App id | `com.beemdevelopment.aegis` | **`com.victorious.victorauth`** (installs side by side with Aegis) |
| Default theme | Follows the system | **Dark neon** (`#0B0F1A` background, `#00E5FF` cyan, `#FF2BD6` magenta) |
| Icon | Aegis shield | **Victorious hood logo** |

Nothing else changed. The vault encryption, key store, password and biometric unlock, backups and importers are the same code as upstream Aegis. The Java package names are still `com.beemdevelopment.aegis` on purpose, so pulling in upstream updates stays easy.

VictorAuth has no light theme. You can pick Dark (default), AMOLED, System or System (AMOLED) in **Settings > Appearance**. A stored Light choice is treated as Dark, and the System themes always use Dark or AMOLED, never a white background. Only English text ships; the other translations were removed.

## Features (from Aegis)

- Free and open source
- Vault encrypted with AES-256-GCM, unlocked by password (scrypt) or biometrics (Android Keystore)
- Screen capture prevention and tap to reveal
- Works with Google Authenticator style codes: HOTP and TOTP
- Add entries by QR scan, image, or by hand
- Import from other authenticator apps (2FAS, Authy, andOTP, FreeOTP, Google Authenticator, Microsoft Authenticator and more)
- Groups, custom icons, search, custom sorting
- Plain or encrypted export and automatic vault backups

For how the vault is protected, read [docs/vault.md](docs/vault.md). Common questions are in [FAQ.md](FAQ.md).

## Standalone

VictorAuth runs on its own. It does not need any other Victorious app.

## Build

You need JDK 17 or newer and the Android SDK (compileSdk 36).

```bash
git clone https://github.com/Victorious93/VictorAuth.git
cd VictorAuth
./gradlew assembleDebug
```

The debug APK is at `app/build/outputs/apk/debug/app-debug.apk`. The debug build installs as `com.victorious.victorauth.debug` and shows as "VictorAuth Dev".

Run the unit tests with `./gradlew test`. GitHub Actions builds the debug APK on every push and pull request (see `.github/workflows/build-app-workflow.yaml`).

Release builds need your own signing key. This repo does not contain one and does not publish releases.

## Keep up with Aegis (sync from upstream)

```bash
git remote add upstream https://github.com/beemdevelopment/Aegis.git   # once
git fetch upstream
git checkout -b sync/upstream-$(date +%Y%m%d) master
git merge upstream/master
# fix any conflicts (most likely app/build.gradle, strings.xml, colors.xml, themes.xml, icons)
./gradlew assembleDebug
```

Then open a pull request. The files VictorAuth changed are: `app/build.gradle`, `app/src/main/res/values/{colors,strings,themes}.xml`, the launcher icons under `app/src/main/res/mipmap-*`, `app/src/main/res/drawable/{app_icon,ic_aegis_iconx}.png`, `Preferences.java` (default theme), and this README.

## Credit and license

- **Aegis Authenticator** is made by [Beem Development](https://github.com/beemdevelopment/Aegis) and its contributors. All the upstream copyright notices are kept.
- VictorAuth is licensed under the **GNU General Public License v3.0**, the same as Aegis. See [LICENSE](LICENSE).
- The Aegis name and icon belong to their authors. VictorAuth is not made by or endorsed by Beem Development.
- Victorious changes by Victorious (Don Victor, Team Victorious).

## Safety note

An authenticator guards your logins. Keep encrypted backups of your vault somewhere safe, and test restoring one. If you lose the vault and the backup, the codes are gone.
