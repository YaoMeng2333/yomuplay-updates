# YōmuPlay OTA Distribution

This public repository distributes release APKs and update metadata only. The YōmuPlay application source code remains in its separate private repository.

## Independent update channels

| Channel | Manifest | Purpose |
| --- | --- | --- |
| Stable | `stable.json` | Verified releases for everyday use |
| Beta | `beta.json` | Pre-release builds with known issues and testing notes |
| CI | `ci.json` | Latest successful automated build; experimental and potentially unstable |

The app reads:
- https://raw.githubusercontent.com/YaoMeng2333/yomuplay-updates/main/stable.json
- https://raw.githubusercontent.com/YaoMeng2333/yomuplay-updates/main/beta.json
- https://raw.githubusercontent.com/YaoMeng2333/yomuplay-updates/main/ci.json

APKs will be stored under `stable/yomuplay.apk`, `beta/yomuplay.apk`, and `ci/yomuplay.apk`. A manifest is published only after the corresponding APK is built, signed, measured, and hashed.

## Security

- Never commit source code, keystores, signing passwords, or access tokens here.
- All channels must use the same long-lived Android signing certificate.
- The app validates package name, version, signing certificate, APK size, and SHA-256 before installation.
- Android's system installation confirmation remains required.
