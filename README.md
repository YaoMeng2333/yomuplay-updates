# ⚠ 警告 / WARNING

**本软件严禁中国大陆用户使用！禁止通过任意手段将此软件传播至中国大陆的网络！由此造成的一切法律后果，均由使用者承担！本作者概不负责。**

**This software is strictly prohibited for users in mainland China. Distributing this software into mainland China's networks by any means is strictly prohibited. Any and all legal consequences arising from such use or distribution shall be borne solely by the user. The author assumes no responsibility whatsoever.**

---

> **分发暂停 / Distribution Paused**：安装包已下架，OTA 更新暂停，加固完成后恢复。APK downloads removed; OTA paused until hardening completes.

# YōmuPlay OTA Distribution

This public repository distributes signed Android APKs and update metadata only. The YōmuPlay application source code remains in its separate private repository.

## Update channels

| Channel | Manifest | Current status |
| --- | --- | --- |
| Stable | `stable.json` | Reserved; automated publishing and approval gates are not complete |
| Beta | `beta.json` | Reserved; automated publishing and approval gates are not complete |
| Experimental CI | `ci.json` | Paused pending hardening |

The Flutter client reads:
- https://raw.githubusercontent.com/YaoMeng2333/yomuplay-updates/main/stable.json
- https://raw.githubusercontent.com/YaoMeng2333/yomuplay-updates/main/beta.json
- https://raw.githubusercontent.com/YaoMeng2333/yomuplay-updates/main/ci.json

## Security and release invariants

- Never commit source code, keystores, signing passwords, or access tokens here.
- All installable channels must use the same application ID and long-lived Android signing certificate.
- The app validates package name, version, signing certificate, APK size, and SHA-256 before installation.
- Release notes must include Simplified Chinese and English sections.
- A manifest is updated only after every referenced asset is uploaded and verified.
- Android's system installation confirmation remains required.
