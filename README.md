<div align="center">

# 🛡️ Safety Pin

### Check a link before you open it.

A Flutter + Kotlin Android app that intercepts web links, checks them with Google Safe Browsing, and gives users control over what happens next.

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Kotlin](https://img.shields.io/badge/Native-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

[**Download Latest APK**](https://github.com/sachin35544/Safety_Pin/releases/latest)

</div>

---

## Overview

Safety Pin adds a link-checking step before HTTP and HTTPS links are opened. It uses Android's browser-intent integration and Google Safe Browsing to check URLs, then routes safe links to the browser selected by the user. Potentially unsafe links show a warning and can be inspected in an in-app WebView.

## Screenshots

Add your app screenshots to the `screenshots/` folder using the filenames below.

| Link scanning | Security warning | Browser selection |
|:---:|:---:|:---:|
| ![Scanning screen](screenshots/scanning.png) | ![Warning screen](screenshots/warning.png) | ![Browser selection screen](screenshots/browser-selection.png) |

## Features

- **Automatic link interception** — receives HTTP and HTTPS links through Android `ACTION_VIEW` intents.
- **Google Safe Browsing checks** — checks URLs for malware, social engineering, unwanted software, and potentially harmful applications.
- **Clear threat states** — displays scanning, secure, and dangerous states with a warning workflow for unsafe results.
- **In-app WebView preview** — lets users inspect a flagged page before deciding what to do.
- **Choose a default browser** — discovers installed browsers, displays their names and icons, and remembers the selected browser.
- **Safe-link redirection** — opens checked links in the selected browser.
- **Fallback behavior** — uses a basic local suspicious-term check if the Safe Browsing request fails or times out.
- **Dark Material interface** — charcoal-and-gold styling with distinct security status indicators.

## Engineering Highlights

- Built a **Flutter–Kotlin MethodChannel** bridge for Android link interception, browser discovery, browser-role management, and URL handoff.
- Integrated Android `Intent.ACTION_VIEW` and `RoleManager.ROLE_BROWSER` to support browser handling on Android 10 and newer, with a settings-based fallback on older versions.
- Used `PackageManager` to discover compatible browsers dynamically and transfer browser names and icons to Flutter.
- Added a **four-second Safe Browsing request timeout** and a local fallback path for API or network failures.
- Implemented an explicit unsafe-link decision flow with a warning dialog and an in-app WebView preview.
- Persisted the user's browser preference with `SharedPreferences` without adding a database or application backend.

## Tech Stack

| Area | Technologies |
|---|---|
| App UI and logic | Flutter, Dart, Material Design |
| Android integration | Kotlin, Android Intents, `RoleManager`, `PackageManager` |
| Platform bridge | Flutter `MethodChannel` |
| URL reputation | Google Safe Browsing API v4 |
| In-app webpage view | `webview_flutter` |
| Local preferences | `shared_preferences` |
| External navigation | `url_launcher` |
| HTTP requests | `http` |
| Build tooling | Gradle Kotlin DSL, Java 17 |

## Project Structure

```text
Safety_Pin/
├── lib/
│   ├── main.dart                    # App bootstrap, theme, MethodChannel listener
│   ├── browser_selection_screen.dart # Browser setup and selection UI
│   ├── scanning_overlay.dart        # URL checks and safe/unsafe decisions
│   └── safe_webview.dart            # In-app webpage preview
├── android/
│   └── app/src/main/
│       ├── AndroidManifest.xml      # HTTP/HTTPS intent filters
│       └── kotlin/.../MainActivity.kt # Native Android integration
├── pubspec.yaml
├── pubspec.lock
├── analysis_options.yaml
├── LICENSE
└── README.md
```

## Platform Requirements

- Android 11 (API level 30) or newer
- Android compile SDK 36
- Java/Kotlin JVM target 17
- Internet access for Google Safe Browsing URL checks

## Security & Limitations

- **Keep API credentials private.** Do not commit the Google Safe Browsing API key to a public repository or include it in a public README. Configure credentials through an appropriate secure setup before distributing the app.
- The local suspicious-term fallback is a basic heuristic, not a replacement for Google Safe Browsing. A link marked non-suspicious by this fallback is **not guaranteed to be safe**.
- Link reputation checks depend on network connectivity and the availability/configuration of the Safe Browsing API.
- Safety Pin is an additional link-checking layer, not a guarantee against every malicious or deceptive website. Review unfamiliar links carefully.

## Source Code Access

This repository is intended as a project showcase. Source-code access and a technical walkthrough can be requested through the contact details below.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.

---

<div align="center">

### Developer

**Sachin Kumawat**

[![Email](https://img.shields.io/badge/Email-sachinkumawat.n%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:sachinkumawat.n@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-sachin35544-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sachin35544)

</div>
