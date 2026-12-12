# Build Android 14 APK

The Android app is a WebView for the published site. Release builds use the
existing application ID and signing key, with Android 14 (API 34) as the target.

Add these repository Actions secrets before running the
**Build Android 14 APK** workflow:

- `ANDROID_KEYSTORE_BASE64`: original release keystore encoded as Base64
- `ANDROID_STORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

The workflow verifies that the generated APK uses the same signing certificate
as `Meta-do-PapaWemba.apk` before publishing a downloadable build artifact.
After the secrets are configured and the build workflow is on `main`, run
**Actions → Build Android 14 APK → Run workflow** and download the artifact.
