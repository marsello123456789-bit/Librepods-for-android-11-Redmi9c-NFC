# LibrePods for android 11 (Redmi 9c NFC) - English README

## Project Summary
LibrePods - AirPods liberated from Apple's ecosystem. This repository contains the patched version (v1.0.4-patched) that enables hearing-aid activation for AirPods Pro 2 on Redmi 9c NFC (MIUI 12.5, Android 11) without Xposed/LSPosed.

## What's Included

### 1. v4 Magisk Module (`librepods-bt-l2cap-v4.zip`)
- **5 patches** in `/system/lib/libbluetooth.so`
- Forces FCR BASIC mode + Apple VendorID spoofing (0x004C / 0x0001)
- **SHA256**: `8bc29d8045cff0b3abb23a9d7e9ae3e9941f686234251cef61c1d3306ea1fd55`
- **Size**: 2,685,887 bytes

### 2. Patched APK (`app-foss-debug.apk`)
- **Version**: 1.0.4-patched
- **Size**: 58,474,946 bytes
- **SHA256**: `21d06aca772ec979caf271f39b7d22e96524314f477378ab25b225acf3435a71`
- **Features**: 
  - AACP L2CAP connectivity fixed
  - ATT socket isolation (doesn't block AACP handshake)
  - Full Russian localization
  - Hearing-aid support

### 3. Russian Localization
- Full translation of 200+ strings in `values-ru/strings.xml`
- All menu items, buttons, and labels translated

## Supported Device
- **Redmi 9c NFC** (M2006C3MNG)
- **MIUI**: V125 (MIUI 12.5)
- **Android**: Android 11 (API 30)
- **Architecture**: armeabi-v7a
- **AirPods MAC**: `40:B3:FA:7A:8D:6C`

## Installation

### Step 1: Install Magisk Module
1. Download `librepods-bt-l2cap-v4.zip`
2. Open Magisk Manager → Modules → Install Module
3. Select the zip file
4. Reboot device
5. Verify: `su -c "sha256sum /system/lib/libbluetooth.so"` → `8bc29d8045cff0b3abb23a9d7e9ae3e9941f686234251cef61c1d3306ea1fd55`

### Step 2: Install APK
1. Connect phone to PC via USB
2. Enable USB debugging
3. Install: `adb install -r app-foss-debug.apk`
4. **Never use**: `pm clear me.kavishdevar.librepods`

### Step 3: Connect AirPods
1. Open AirPods case near phone
2. Connect via Bluetooth (Settings → Bluetooth)
3. Grant app permissions

### Step 4: Enable Hearing-Aid
1. Open LibrePods app
2. Go to "Hearing Aid" (Слуховой аппарат)
3. Toggle ON
4. Configure: Amplification, Tone, Conversation Boost, Ambient Noise Reduction

## What's Fixed (Compared to Original)

| Issue | Before | After |
|-------|--------|-------|
| AACP L2CAP | Rejected with reason 0x0004 | Stable connection |
| ATT socket | Blocks AACP handshake | Isolated, doesn't block |
| Russian UI | English only | Fully translated |
| Hearing-aid | May not enable | Works via AACP commands |

## Repository Structure

```
LibrePods-for-android-11-Redmi9c-NFC/
├── app-foss-debug.apk          # Patched APK (58.5 MB)
├── librepods-bt-l2cap-v4.zip   # Magisk module (2.7 MB)
├── INSTALLATION_GUIDE_RU.md    # Russian installation guide
└── README.md                   # This file
    └── README_ENG.md           # English README
```

## Credits
- Developed by LibrePods community
- Based on Android 11 (API 30) / MIUI 12.5
- No Xposed/LSPosed required
- Special thanks to all testers

## License
This project is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

## Contact
- GitHub Issues: for bug reports and feature requests
- For support: check the INSTALLATION_GUIDE_RU.md included in the repository