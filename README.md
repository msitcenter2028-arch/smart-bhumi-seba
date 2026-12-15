# Smart Bhumi Seba Android source

This project can be built from a phone using GitHub Actions.

## Phone-only build steps
1. Create a GitHub repository.
2. Extract this ZIP on your phone.
3. Upload the contents of this project to the repository root (include `pubspec.yaml`, `lib/`, and `.github/`).
4. Open the repository's Actions tab.
5. Select "Build Android APK" and press "Run workflow" (or wait for the first push workflow).
6. When the run completes successfully, open the run and download the `smart-bhumi-seba-apk` artifact.
7. Extract the downloaded artifact ZIP; it contains `app-release.apk`.

## Build workflow
`.github/workflows/build-apk.yml` creates Android platform files, fetches packages, builds the release APK and uploads it as an artifact.

## Scope and limitations
- This is a starter project, not a fully verified production app.
- Government portals open in an in-app WebView; portal availability and login are controlled by the government sites.
- It does not directly access government databases.
- The inheritance screen currently gathers information and creates a case summary; it does not calculate legally valid shares.
- Check the APK on your own phone before sharing it.
