# Vexo

Vexo is Alfred's homemade, voice-reactive AI assistant. It combines a single-page web interface with a Google Apps Script backend and Google Drive storage. The goal is to make Vexo feel like a personal spoken assistant—not just a chat box—and to keep improving it as a web app and Android app.

> **Project status:** Experimental and actively being developed. The web app is in `index.html`. The Android wrapper is maintained separately in the [VexoApk repository](https://github.com/AlfredTal/VexoApk). Features and compatibility may change.

## What Vexo is designed to do

- Listen for the wake phrase “Vexo,” then accept a command during a short active listening window. It also has a longer conversation mode.
- Reply using speech synthesis and show activity through a circular, animated audio visualizer.
- Provide a chat drawer, settings, model selection, learning progress, and notifications.
- Learn and save study notes, list saved material, and store generated notes or files in Google Drive.
- Use a Google Apps Script web app for chat and other backend actions, with model fallback, usage quotas, request handling, and developer moderation tools.
- Load media such as the avatar and background from Drive-backed assets.

The web frontend is intentionally kept in a single `index.html` file for simple hosting. Browser speech recognition works best in Chromium-based browsers and depends on the browser and device providing speech services.

## How the pieces fit together

```text
Browser or Android app
        |
        +-- Vexo web interface (index.html)
        |      +-- Web Speech APIs, where available
        |      +-- Android native speech bridge in the APK
        |
        +-- Google Apps Script web app (chat, learning, quota and moderation actions)
        +-- Google Drive (saved notes and media assets)
```

This repository contains the web interface. The Apps Script backend and Drive data are managed separately and are not included here. The Android project is in [VexoApk](https://github.com/AlfredTal/VexoApk); it packages the interface in an Android WebView and provides a native Android speech-recognition fallback when the WebView does not expose browser speech recognition.

## Current progress

- **Web app:** The single-page Vexo interface and its voice, visualizer, chat, learning, settings, and backend-connected features are the foundation of the project.
- **Android app:** A WebView-based Android prototype has been created. The HTML interface is bundled in the app, while backend requests and remote Drive assets still require internet access. Android microphone permission and a native speech-recognition bridge are implemented.
- **Build:** The Android project has successfully produced a debug APK through GitHub Actions. It is for testing, not a signed release for public distribution.
- **Device testing:** The APK still needs thorough testing on a real Android phone or tablet, especially microphone permission, speech recognition, app pause/resume behavior, and backend connectivity.

## Plans

1. Test the current Android build on real devices and fix voice, permission, and lifecycle issues.
2. Keep the web app and Android-bundled copy of `index.html` in sync as Vexo changes.
3. Improve asset caching and offline behavior. The interface is bundled locally, but chat, learning, and remote assets currently need a connection.
4. Improve Android usability and reliability without rewriting the existing web interface unnecessarily.
5. Harden backend authentication and protect secrets. Anything shipped in browser code or an APK can be inspected, so frontend values must not be treated as secret credentials.
6. Prepare a properly signed release build only after testing; signing keys and passwords must be kept private and outside the repository.

## Running and testing

- **Web:** Open `index.html` in a modern browser. For the best voice support, use a current version of Chrome or Edge and grant microphone access. Some browser features may require serving the page from a local web server rather than opening it as a `file://` URL.
- **Android:** See the [VexoApk repository](https://github.com/AlfredTal/VexoApk) for the Android wrapper and its build workflow. Download the debug APK artifact from a successful GitHub Actions run to install it for testing. Online assistant features require internet access; Android speech recognition availability can depend on the device and its installed speech service.

## Security and privacy notes

Vexo sends assistant requests to its configured backend and may use Google Drive for saved material and media. Do not put API keys, passwords, private tokens, or signing credentials in `index.html`, this README, or any APK. Frontend code can be viewed and extracted. Keep backend credentials in server-side configuration, review what user data is stored, and use backend-enforced authorization and quotas. Rotate any credential that has been exposed.

## Contributing and changes

This is a personal project under active development. When changing the web interface, test its normal browser behavior and verify that the Android copy remains compatible. Update this README when the architecture, supported features, or development status changes.
