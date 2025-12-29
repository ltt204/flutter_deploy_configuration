# Flutter CI/CD Configuration

A production-ready CI/CD setup for Flutter Android applications using **GitHub Actions**, **Fastlane**, **Firebase App Distribution**, and **Google Play Store**.

## Quick Start

This repository automates:
- ✅ Code linting and testing on pull requests
- ✅ AAB builds and releases to Google Play Store
- ✅ Distribution to Firebase App Distribution for QA testing

## Prerequisites

- **Flutter SDK** 3.x
- **Android SDK** (API 21+)
- **Java JDK 17**
- **Ruby 3.2+** (for Fastlane)
- **GitHub** repository
- **Firebase** project with App Distribution
- **Google Play Console** account with service account

## Setup

### 1. Android Build Configuration

```bash
cp android/key.properties.example android/key.properties
```

Edit `android/key.properties`:
```properties
storePassword=YOUR_PASSWORD
keyPassword=YOUR_PASSWORD
keyAlias=YOUR_ALIAS
storeFile=../app/upload-keystore.jks
```

### 2. Setup Local SDK Paths

```bash
cp android/local.properties.example android/local.properties
```

Edit with your SDK paths:
```properties
sdk.dir=/path/to/android/sdk
flutter.sdk=/path/to/flutter/sdk
```

### 3. Firebase Configuration

```bash
cp android/app/google-services.json.example android/app/google-services.json
```

Download `google-services.json` from Firebase Console and place it at `android/app/google-services.json`.

### 4. Install Fastlane

```bash
cd android
bundle install
cd ..
```

### 5. Configure GitHub Secrets

Add to **Settings** → **Secrets and variables** → **Actions**:

| Secret | How to Get |
|--------|-----------|
| `KEYSTORE` | `base64 -w 0 android/app/upload-keystore.jks` |
| `KEYSTOREPASSWORD` | From `key.properties` |
| `ALIAS` | From `key.properties` |
| `KEYPASSWORD` | From `key.properties` |
| `FIREBASE_SERVICE_ACCOUNT_KEY` | `base64 -w 0 firebase-service-account.json` |
| `FIREBASE_APP_ID` | From Firebase Console |
| `PLAY_STORE_JSON_KEY` | From Google Play Console (raw JSON) |

## Workflows

**`workflows/lint-test.yml`** - Runs on pull requests to main
- Lints and tests code
- Reports coverage to Codecov

**`workflows/release.yml`** - Runs on pushes to main
- Builds AAB
- Releases to Google Play Store (internal track)
- Distributes to Firebase App Distribution

## Fastlane Lanes

Located in `android/fastlane/Fastfile`:

```bash
# Build AAB
cd android && bundle exec fastlane build_aab

# Build APK
cd android && bundle exec fastlane build_apk

# Upload to Firebase App Distribution
cd android && bundle exec fastlane upload_internal

# Build and distribute APK
cd android && bundle exec fastlane build_and_distribute_apk

# Release to Google Play Store
cd android && bundle exec fastlane release_to_play_store
```

## Troubleshooting

**Keystore Not Found**: Ensure keystore is at `android/app/upload-keystore.jks`

**Firebase Upload Fails**: Verify `FIREBASE_APP_ID` format and service account permissions

**Play Store Upload Fails**: Ensure service account has **Release Manager** role

**Secret Decoding Error**: Use `base64 -w 0` without line breaks; paste raw JSON for `PLAY_STORE_JSON_KEY`

## Best Practices

- **Never commit** `key.properties`, `google-services.json`, or `.jks` files
- Use `.gitignore` to prevent accidental commits
- Rotate service account keys periodically
- Start with `internal` track, then promote to `beta`, then `production`
- Test on multiple devices before production release

## License

This project is provided as a template for educational and commercial use.
