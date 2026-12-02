# Lumina — Animated EPUB Reader (Android App)

This is a ready-to-build Android project that wraps the **Lumina** animated EPUB reader in a native Android WebView with `.epub` file picker support.

## How to Build the APK Without Android Studio (GitHub Actions)

1. Create a new repository on [GitHub](https://github.com/new) (public or private).
2. Extract this `.zip` file and upload **all files and folders** (including the `.github` folder) to the repository.
3. Open the **Actions** tab in your GitHub repository.
4. Click the **Build Lumina APK** workflow run (or click **Run workflow** if needed) and wait ~2 minutes for the green checkmark.
5. Scroll to the bottom of the workflow summary under **Artifacts** and download **`lumina-reader-apk`**.
6. Unzip it to get `app-debug.apk`, transfer it to your Android phone, and tap to install.

## How to Build Locally (Android Studio)

1. Open this folder in **Android Studio**.
2. Wait for Gradle Sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
