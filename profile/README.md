<div align="center">

# Dsyphr

**A quieter place to talk across Indian languages.**

[![Status](https://img.shields.io/badge/status-closed%20beta-c026d3)](https://dsyphr.github.io)
[![Platform](https://img.shields.io/badge/platform-Android-3ddc84)](https://dsyphr.github.io)
[![License](https://img.shields.io/badge/license-GPL--3.0--only-blue)](https://github.com/Dsyphr/App/blob/main/LICENSE)

[Website](https://dsyphr.github.io) · [Privacy](https://dsyphr.github.io/privacy/) · [Support](https://dsyphr.github.io/support/) · [Request access](mailto:dsyphr7@gmail.com?subject=Dsyphr%20closed%20beta%20access)

</div>

## What we are building

Dsyphr is an Android chat app for two people who do not share a first language.
Each person writes in the language they know, and every message arrives in the
language they prefer — translated on the phone, not by a translation service.

- **21 Indic languages plus English**, with English as the shared pivot.
- **On-device translation** using AI4Bharat IndicTrans2 and ONNX Runtime, with
  IndicXlit for romanized input. Both models ship in the APK; after the first
  copy into app storage, translation works offline.
- **Google-only sign-in** with the native Android account picker. No separate
  password and no email/SMTP dependency.
- **Quiet Signal design** in system, light and dark themes.
- **Safety controls** to block and report from any chat, with a blocklist in
  Settings.
- **Private by default**: no ads, no analytics, no third-party trackers, and a
  private lock-screen notification.

## Projects

| Repository | What it is |
|---|---|
| [App](https://github.com/Dsyphr/App) | Android app, on-device translation modules, Supabase schema and Edge Functions |
| [dsyphr.github.io](https://github.com/Dsyphr/dsyphr.github.io) | Website, privacy policy, terms, support and account deletion |
| [.github](https://github.com/Dsyphr/.github) | Organization profile and shared community health files |

## Status

`v1.0.11` is a **closed, invite-only beta**. Google OAuth remains in Testing, so
only Google accounts on the test-user list can sign in. Signed APKs are shared
with invited testers and updated in-app over Wi-Fi; there is no Play Store
listing and this is not a public launch.

We are keeping the first group small. To ask for a place, email
[dsyphr7@gmail.com](mailto:dsyphr7@gmail.com?subject=Dsyphr%20closed%20beta%20access)
with the language pair you would like to try and the Google account you would
use.

## Under the hood

Kotlin and Jetpack Compose on Android 8.0+, Supabase Auth/Postgres/RLS/Realtime,
Firebase Cloud Messaging, and AI4Bharat IndicTrans2 plus IndicXlit in INT8
through ONNX Runtime. The app ships with encrypted session storage,
server-stamped messages, signed in-app updates and fail-closed push handling.
Translation inference stays on the device.

## Contributing

The project is not accepting unsolicited feature pull requests during the closed
beta. Focused bug reports, accessibility findings and security reports are
welcome. Read [CONTRIBUTING.md](https://github.com/Dsyphr/.github/blob/main/CONTRIBUTING.md) before opening an issue or a
pull request.

- **Bugs and access:** [SUPPORT.md](https://github.com/Dsyphr/.github/blob/main/SUPPORT.md)
- **Security:** [SECURITY.md](https://github.com/Dsyphr/.github/blob/main/SECURITY.md) — please report privately.
- **Community:** [CODE_OF_CONDUCT.md](https://github.com/Dsyphr/.github/blob/main/CODE_OF_CONDUCT.md)

## License

The app and translation modules are licensed under
[GPL-3.0-only](https://github.com/Dsyphr/App/blob/main/LICENSE). The website and
documentation are provided for the Dsyphr service; see each repository for
details.
