# YōmuPlay OTA Distribution

This public repository distributes signed Android APKs and update metadata only. The YōmuPlay application source code remains in its separate private repository.

## Update channels

| Channel | Manifest | Current status |
| --- | --- | --- |
| Stable | `stable.json` | Reserved; automated publishing and approval gates are not complete |
| Beta | `beta.json` | Reserved; automated publishing and approval gates are not complete |
| Experimental CI | `ci.json` | Active experimental track; the previously verified release is a single-APK schema v1 publication |

The Flutter client reads:
- https://raw.githubusercontent.com/YaoMeng2333/yomuplay-updates/main/stable.json
- https://raw.githubusercontent.com/YaoMeng2333/yomuplay-updates/main/beta.json
- https://raw.githubusercontent.com/YaoMeng2333/yomuplay-updates/main/ci.json

## APK layout

The planned four-asset layout uses a channel-specific directory. Supported release ABIs are `arm64-v8a`, `armeabi-v7a`, and `x86_64`; Universal includes all three. The current Experimental CI path is `ci/`; Stable and Beta paths will be populated only after their release workflows are implemented.

- `<channel>/yomuplay-android-arm64-v8a.apk`
- `<channel>/yomuplay-android-armeabi-v7a.apk`
- - `<channel>/yomuplay-android-x86_64.apk`
- `<channel>/yomuplay-android-universal.apk`

The existing `ci.json` is still the previously verified schema v1 single-APK manifest. A schema v2 manifest may be published only after all four APKs have been built, signed, independently validated, uploaded, and hashed. Until the new workflow has passed CI and the assets have been inspected in a real Release, do not treat the four-APK pipeline as operational.

## Security and release invariants

- Never commit source code, keystores, signing passwords, or access tokens here.
- All installable channels must use the same application ID and long-lived Android signing certificate.
- The app validates package name, version, signing certificate, APK size, and SHA-256 before installation.
- Schema v2 requires exactly four unique ABI variants.
- Release notes must include Simplified Chinese and English sections.
- A manifest is updated only after every referenced asset is uploaded and verified.
- Android's system installation confirmation remains required.
