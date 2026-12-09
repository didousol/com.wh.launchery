# WH LAUNCHERY — Android WebView starter

This project packages the supplied Google Stitch HTML screens into a landscape Android WebView app.

## Included source screens
- `app/src/main/assets/index.html` — main cockpit
- `app/src/main/assets/settings.html` — settings
- `app/src/main/assets/radio.html` — World Radio

The supplied design system and reference screenshot are retained at the project root. Screen links were mapped to the three packaged HTML files, and the viewport metadata was set for the requested 1280x720 target. The HTML/CSS visual styling has otherwise been left intact.

## Build a debug APK

1. Create a new GitHub repository and upload the contents of this folder.
2. Open **Actions** and run **Build WH LAUNCHERY APK** (or push to `main`/`master`).
3. Download the `WH-LAUNCHERY-debug-apk` artifact from the completed workflow run.
4. Extract `app-debug.apk` and install it on the head unit.

You can also open this folder in Android Studio and run the `app` configuration.

## Important implementation notes
- The original Stitch files depend on Tailwind's CDN, Google Fonts, Material Symbols, and remote `lh3.googleusercontent.com` images. Internet access is currently required for those resources to render fully. For reliable offline use, these dependencies should be downloaded and bundled locally in a later asset-packaging pass.
- This is the first Android packaging pass. The HTML screens are preserved; this does not yet implement live vehicle speed/OBD-II, Android media-session integration, automatic Google Maps foreground detection, GPS telemetry, or other native vehicle integrations.
- The project includes both normal launcher and Android HOME intent filters so Android can offer WH LAUNCHERY as a home app.
- No APK was compiled in this environment because Android SDK/Gradle are not installed here. GitHub Actions is configured to perform the build.
