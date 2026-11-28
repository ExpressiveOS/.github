# ExpressiveOS

Pure AOSP Android 17 ROM (ExpressiveOS 2.0) — Core Platform, Frameworks, Apps, Vendor & Manifest

## Quick Links

- **ROM Manifest (`expressiveos-2.0`, AOSP `android-17.0.0_r1` + monthly ASB):** [`ExpressiveOS/manifest`](https://github.com/ExpressiveOS/manifest)
- **Build Kit, Release Tools & Web Flasher:** [`denson9874/Denson9874-Device-Central`](https://github.com/denson9874/Denson9874-Device-Central)
- **Expressive Launcher:** [`denson9874/ExpressiveLauncher`](https://github.com/denson9874/ExpressiveLauncher)
- **Live OTA Feed:** [`denson9874/expressiveos_ota`](https://github.com/denson9874/expressiveos_ota)

## Organization Structure

| Organization | Purpose |
|---|---|
| [`ExpressiveOS`](https://github.com/ExpressiveOS) | Core ROM platform, frameworks, custom apps, vendor/UI, manifest & Git LFS store |
| [`ExpressiveOS-Devices`](https://github.com/ExpressiveOS-Devices) | Google Pixel device trees (`cheetah`, `husky`, `kodiak`, `grizzly`, `cubs`, `yogi`), vendor blobs & Pixel HALs |
| [`ExpressiveOS-ASB`](https://github.com/ExpressiveOS-ASB) | Pure upstream AOSP repositories carrying monthly Android Security Bulletin (ASB) cherry-picks |
| [`ExpressiveOS-Legacy`](https://github.com/ExpressiveOS-Legacy) | Archived read-only ExpressiveOS 1.x repositories |

## Filter by Parent Function

[Manifest & Infrastructure](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-infra) · [Core Runtime & Build System](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-core-build) · [Android Frameworks](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-frameworks) · [System Daemons & SEPolicy](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-system) · [Hardware & HAL Interfaces](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-hardware) · [Apps](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-apps) · [Mainline Modules](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-modules) · [System Services](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-services) · [Content Providers](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-providers) · [External Libraries](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-external) · [Device Trees](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-devices) · [Vendor, GMS, Themes & Overlays](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-vendor) · [Kernel Configs](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-kernel) · [Legacy SDK](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-sdk)

## Repositories by Parent Function (127 total)

### Manifest & Infrastructure (2) — [`topic:fn-infra`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-infra)

| Repository | Role / Description |
|---|---|
| [`blobs`](https://github.com/ExpressiveOS/blobs) | Git LFS object store for ExpressiveOS vendor_gms, vendor_google_cheetah, and vendor_google_husky |
| [`manifest`](https://github.com/ExpressiveOS/manifest) | ExpressiveOS repo manifest (expressiveos-2.0 pure AOSP android-17.0.0_r1 + ASB pins) |

### Core Runtime & Build System (5) — [`topic:fn-core-build`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-core-build)

| Repository | Role / Description |
|---|---|
| [`art`](https://github.com/ExpressiveOS/art) | Android Runtime (ART) for ExpressiveOS 2.0 |
| [`bionic`](https://github.com/ExpressiveOS/bionic) | Bionic C library and linker with ExpressiveOS 2.0 compatibility patches |
| [`bootable_recovery`](https://github.com/ExpressiveOS/bootable_recovery) | Android Recovery and fastbootd for ExpressiveOS 2.0 |
| [`build`](https://github.com/ExpressiveOS/build) | AOSP Make build system and releasetools (build/make) for ExpressiveOS 2.0 |
| [`build_soong`](https://github.com/ExpressiveOS/build_soong) | Soong build system (build/soong) for ExpressiveOS 2.0 |

### Android Frameworks (6) — [`topic:fn-frameworks`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-frameworks)

| Repository | Role / Description |
|---|---|
| [`frameworks_av`](https://github.com/ExpressiveOS/frameworks_av) | Android multimedia/audio frameworks (frameworks/av) with ViPER4Android hooks |
| [`frameworks_base`](https://github.com/ExpressiveOS/frameworks_base) | Core Android framework, SystemUI, and Material 3 Expressive UX for ExpressiveOS 2.0 |
| [`frameworks_hardware_interfaces`](https://github.com/ExpressiveOS/frameworks_hardware_interfaces) | Android framework hardware AIDL/HIDL interfaces (stats V3 for CP3A/CP4A Pixel vendor) |
| [`frameworks_libs_systemui`](https://github.com/ExpressiveOS/frameworks_libs_systemui) | Shared SystemUI/Monet libraries (frameworks/libs/systemui) with EXPRESSIVE defaults |
| [`frameworks_native`](https://github.com/ExpressiveOS/frameworks_native) | Native Android framework services (SurfaceFlinger, InputFlinger, Binder) for ExpressiveOS 2.0 |
| [`frameworks_opt_telephony`](https://github.com/ExpressiveOS/frameworks_opt_telephony) | Android telephony framework (frameworks/opt/telephony) for ExpressiveOS 2.0 |

### System Daemons & SEPolicy (4) — [`topic:fn-system`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-system)

| Repository | Role / Description |
|---|---|
| [`system_core`](https://github.com/ExpressiveOS/system_core) | Android init, libcutils, adb/fastboot core utilities (system/core) for ExpressiveOS 2.0 |
| [`system_fs_fs_mgr`](https://github.com/ExpressiveOS/system_fs_fs_mgr) | Filesystem mount and dynamic partition manager (system/fs/fs_mgr) for ExpressiveOS 2.0 |
| [`system_sepolicy`](https://github.com/ExpressiveOS/system_sepolicy) | Platform SELinux policies (system/sepolicy) for ExpressiveOS 2.0 |
| [`system_update_engine`](https://github.com/ExpressiveOS/system_update_engine) | A/B seamless OTA update engine (system/update_engine) with performance mode |

### Hardware & HAL Interfaces (6) — [`topic:fn-hardware`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-hardware)

| Repository | Role / Description |
|---|---|
| [`hardware_expressiveos_interfaces`](https://github.com/ExpressiveOS/hardware_expressiveos_interfaces) | ExpressiveOS vendor AIDL HAL interfaces (health, powershare, touch) |
| [`hardware_google_camera`](https://github.com/ExpressiveOS/hardware_google_camera) *(Devices)* | Google Pixel camera HAL (hardware/google/camera) with Soong namespace guards |
| [`hardware_google_interfaces`](https://github.com/ExpressiveOS/hardware_google_interfaces) *(Devices)* | Google Pixel vendor AIDL/HIDL HAL interfaces (display V24) |
| [`hardware_google_pixel`](https://github.com/ExpressiveOS/hardware_google_pixel) *(Devices)* | Google Pixel hardware HALs (health, thermal, power, vibrator) for ExpressiveOS 2.0 |
| [`hardware_google_pixel-sepolicy`](https://github.com/ExpressiveOS/hardware_google_pixel-sepolicy) *(Devices)* | ExpressiveOS 2.0 Pixel SELinux policy (de-Lineaged AOSP + ExpressiveOS HALs) |
| [`hardware_interfaces`](https://github.com/ExpressiveOS/hardware_interfaces) | AOSP HAL interface definitions (hardware/interfaces) for ExpressiveOS 2.0 |

### Apps (16) — [`topic:fn-apps`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-apps)

| Repository | Role / Description |
|---|---|
| [`packages_apps_AppLocker`](https://github.com/ExpressiveOS/packages_apps_AppLocker) | Per-app biometric AppLocker app for ExpressiveOS 2.0 |
| [`packages_apps_BtHelper`](https://github.com/ExpressiveOS/packages_apps_BtHelper) | Bluetooth Devices Helper (battery/anc companion) for ExpressiveOS 2.0 |
| [`packages_apps_ColumbusService`](https://github.com/ExpressiveOS/packages_apps_ColumbusService) | Quick Tap (Columbus) back-tap gesture service for ExpressiveOS 2.0 |
| [`packages_apps_EvoEgg`](https://github.com/ExpressiveOS/packages_apps_EvoEgg) | ExpressiveOS Easter Egg showcase app |
| [`packages_apps_Evolver`](https://github.com/ExpressiveOS/packages_apps_Evolver) | Expressive Studio customization hub integrated into Settings |
| [`packages_apps_GameSpace`](https://github.com/ExpressiveOS/packages_apps_GameSpace) | GameSpace gaming overlay and performance manager for ExpressiveOS 2.0 |
| [`packages_apps_LMOFreeform`](https://github.com/ExpressiveOS/packages_apps_LMOFreeform) | LMO Freeform floating-window app for ExpressiveOS 2.0 |
| [`packages_apps_ManagedProvisioning`](https://github.com/ExpressiveOS/packages_apps_ManagedProvisioning) | AOSP ManagedProvisioning with ExpressiveOS 2.0 DayNight GlifV4 theming |
| [`packages_apps_OmniStyle`](https://github.com/ExpressiveOS/packages_apps_OmniStyle) | Header packs and curated wallpaper collections (OmniStyle) for ExpressiveOS 2.0 |
| [`packages_apps_Sandbox`](https://github.com/ExpressiveOS/packages_apps_Sandbox) | App sandboxing and privacy isolation UI for ExpressiveOS 2.0 |
| [`packages_apps_Settings`](https://github.com/ExpressiveOS/packages_apps_Settings) | Android Settings app with Material 3 Expressive UX and Expressive Studio integration |
| [`packages_apps_SystemUIClocks`](https://github.com/ExpressiveOS/packages_apps_SystemUIClocks) | Custom lockscreen clock faces (SystemUIClocks) for ExpressiveOS 2.0 |
| [`packages_apps_ThemePicker`](https://github.com/ExpressiveOS/packages_apps_ThemePicker) | Wallpaper & Style ThemePicker with EXPRESSIVE defaults for ExpressiveOS 2.0 |
| [`packages_apps_ThemeStore`](https://github.com/ExpressiveOS/packages_apps_ThemeStore) | ExpressiveOS Theme Store app for icon, font, and style packs |
| [`packages_apps_Updater`](https://github.com/ExpressiveOS/packages_apps_Updater) | ExpressiveOS A/B OTA system updater app |
| [`packages_apps_WallpaperPicker2`](https://github.com/ExpressiveOS/packages_apps_WallpaperPicker2) | AOSP WallpaperPicker2 with downloadable Pixel live wallpaper support |

### Mainline Modules (4) — [`topic:fn-modules`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-modules)

| Repository | Role / Description |
|---|---|
| [`packages_modules_Bluetooth`](https://github.com/ExpressiveOS/packages_modules_Bluetooth) | Bluetooth stack module (packages/modules/Bluetooth) for ExpressiveOS 2.0 |
| [`packages_modules_Connectivity`](https://github.com/ExpressiveOS/packages_modules_Connectivity) | Connectivity and per-app firewall module (packages/modules/Connectivity) |
| [`packages_modules_Wifi`](https://github.com/ExpressiveOS/packages_modules_Wifi) | Wi-Fi module with Wi-Fi timeout controls (packages/modules/Wifi) |
| [`packages_modules_common`](https://github.com/ExpressiveOS/packages_modules_common) | Shared mainline module utilities (packages/modules/common) |

### System Services (4) — [`topic:fn-services`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-services)

| Repository | Role / Description |
|---|---|
| [`packages_services_AxQuickLook`](https://github.com/ExpressiveOS/packages_services_AxQuickLook) | At a Glance / QuickLook weather & status service for ExpressiveOS 2.0 |
| [`packages_services_OmniJaws`](https://github.com/ExpressiveOS/packages_services_OmniJaws) | OmniJaws weather provider service for ExpressiveOS 2.0 |
| [`packages_services_Telecomm`](https://github.com/ExpressiveOS/packages_services_Telecomm) | Android Telecom call management service (packages/services/Telecomm) |
| [`packages_services_Telephony`](https://github.com/ExpressiveOS/packages_services_Telephony) | Android Telephony phone service (packages/services/Telephony) |

### Content Providers (3) — [`topic:fn-providers`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-providers)

| Repository | Role / Description |
|---|---|
| [`packages_providers_ContactsProvider`](https://github.com/ExpressiveOS/packages_providers_ContactsProvider) | ContactsProvider with sourceid lookup collision and ASB fixes |
| [`packages_providers_MediaProvider`](https://github.com/ExpressiveOS/packages_providers_MediaProvider) | MediaProvider with ASB security patches for ExpressiveOS 2.0 |
| [`packages_providers_TelephonyProvider`](https://github.com/ExpressiveOS/packages_providers_TelephonyProvider) | TelephonyProvider with MMS subscription guards and ASB fixes |

### External Libraries (6) — [`topic:fn-external`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-external)

| Repository | Role / Description |
|---|---|
| [`external_FadingEdgeLayout`](https://github.com/ExpressiveOS/external_FadingEdgeLayout) | FadingEdgeLayout UI library with Soong blueprint support |
| [`external_bouncycastle`](https://github.com/ExpressiveOS/external_bouncycastle) | BouncyCastle crypto provider extensions for ExpressiveOS 2.0 |
| [`external_json-c`](https://github.com/ExpressiveOS/external_json-c) | json-c vendor library for Pixel Shannon modem daemon (cbd) |
| [`external_pffft`](https://github.com/ExpressiveOS/external_pffft) | PFFFT fast Fourier transform library for audio effects & spatial audio |
| [`external_steam-audio`](https://github.com/ExpressiveOS/external_steam-audio) | Steam Audio (Phonon) spatial audio library for ExpressiveOS 2.0 |
| [`external_toybox`](https://github.com/ExpressiveOS/external_toybox) | AOSP external/toybox with pkill signal pattern and ASB fixes |

### Device Trees (9) — [`topic:fn-devices`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-devices)

| Repository | Role / Description |
|---|---|
| [`device_google_cubs`](https://github.com/ExpressiveOS/device_google_cubs) *(Devices)* | ExpressiveOS 2.0 device tree for Google Pixel 11 (cubs) |
| [`device_google_grizzly`](https://github.com/ExpressiveOS/device_google_grizzly) *(Devices)* | ExpressiveOS 2.0 device tree for Google Pixel 11 Pro (grizzly) |
| [`device_google_gs201`](https://github.com/ExpressiveOS/device_google_gs201) *(Devices)* | ExpressiveOS 2.0 common board tree for Google Tensor G2 (gs201) |
| [`device_google_husky`](https://github.com/ExpressiveOS/device_google_husky) *(Devices)* | ExpressiveOS 2.0 device tree for Google Pixel 8 Pro (husky) |
| [`device_google_kodiak`](https://github.com/ExpressiveOS/device_google_kodiak) *(Devices)* | ExpressiveOS 2.0 device tree for Google Pixel 11 Pro XL (kodiak) |
| [`device_google_pantah`](https://github.com/ExpressiveOS/device_google_pantah) *(Devices)* | ExpressiveOS 2.0 common device tree for Google Pixel 7 & 7 Pro (pantah/cheetah) |
| [`device_google_shusky`](https://github.com/ExpressiveOS/device_google_shusky) *(Devices)* | ExpressiveOS 2.0 common device tree for Google Pixel 8 & 8 Pro (shusky) |
| [`device_google_yogi`](https://github.com/ExpressiveOS/device_google_yogi) *(Devices)* | ExpressiveOS 2.0 device tree for Google Pixel 11 Pro Fold (yogi) |
| [`device_google_zuma`](https://github.com/ExpressiveOS/device_google_zuma) *(Devices)* | ExpressiveOS 2.0 common board tree for Google Tensor G3 (zuma) |

### Vendor, GMS, Themes & Overlays (10) — [`topic:fn-vendor`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Afn-vendor)

| Repository | Role / Description |
|---|---|
| [`vendor_expressiveos`](https://github.com/ExpressiveOS/vendor_expressiveos) | ExpressiveOS 2.0 pure-AOSP platform config, release flags, overlays, and SELinux policy |
| [`vendor_extras`](https://github.com/ExpressiveOS/vendor_extras) | Shared Compose/M3 Expressive UI components, fonts, and ROM extras (vendor/extras) |
| [`vendor_gms`](https://github.com/ExpressiveOS/vendor_gms) | Pixel Google Mobile Services (GMS) prebuilts and RROs (Git LFS via ExpressiveOS/blobs) |
| [`vendor_gms-mosey`](https://github.com/ExpressiveOS/vendor_gms-mosey) | Pixel Mosey prebuilt companion module for ExpressiveOS 2.0 |
| [`vendor_google_cheetah`](https://github.com/ExpressiveOS/vendor_google_cheetah) *(Devices)* | ExpressiveOS 2.0 proprietary vendor blobs for Google Pixel 7 Pro (cheetah) |
| [`vendor_google_husky`](https://github.com/ExpressiveOS/vendor_google_husky) *(Devices)* | ExpressiveOS 2.0 proprietary vendor blobs for Google Pixel 8 Pro (husky) |
| [`vendor_packages_SettingsGoogle`](https://github.com/ExpressiveOS/vendor_packages_SettingsGoogle) | Pixel SettingsGoogle overlays, updater routing, and ExpressiveOS branding |
| [`vendor_packages_SystemUIGoogle`](https://github.com/ExpressiveOS/vendor_packages_SystemUIGoogle) | Pixel SystemUIGoogle Smartspace Monet tokens and ExpressiveOS integration |
| [`vendor_pixel-style`](https://github.com/ExpressiveOS/vendor_pixel-style) | Pixel audio, charger assets, and Material You / GMS RRO overlays |
| [`vendor_themes`](https://github.com/ExpressiveOS/vendor_themes) | ExpressiveOS 2.0 theme catalog manifests and style overlays |

### Upstream AOSP Security Bulletin (ASB) Forks (34) — [`topic:eos-asb-patch`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Aeos-asb-patch)

<details>
<summary>Show all 34 pure-AOSP monthly ASB security forks (scheduled for <code>ExpressiveOS-ASB</code>)</summary>

| Repository | Parent Function | Description |
|---|---|---|
| [`external_aac`](https://github.com/ExpressiveOS/external_aac) | External Libraries | AOSP external/aac carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_avb`](https://github.com/ExpressiveOS/external_avb) | External Libraries | AOSP external/avb carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_exfatprogs`](https://github.com/ExpressiveOS/external_exfatprogs) | External Libraries | AOSP external/exfatprogs carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_freetype`](https://github.com/ExpressiveOS/external_freetype) | External Libraries | AOSP external/freetype carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_hplip`](https://github.com/ExpressiveOS/external_hplip) | External Libraries | AOSP external/hplip carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_libcupsfilters`](https://github.com/ExpressiveOS/external_libcupsfilters) | External Libraries | AOSP external/libcupsfilters carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_libhevc`](https://github.com/ExpressiveOS/external_libhevc) | External Libraries | AOSP external/libhevc carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_libjxl`](https://github.com/ExpressiveOS/external_libjxl) | External Libraries | AOSP external/libjxl carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_libopenapv`](https://github.com/ExpressiveOS/external_libopenapv) | External Libraries | AOSP external/libopenapv carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_libpng`](https://github.com/ExpressiveOS/external_libpng) | External Libraries | AOSP external/libpng carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_libppd`](https://github.com/ExpressiveOS/external_libppd) | External Libraries | AOSP external/libppd carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_tremolo`](https://github.com/ExpressiveOS/external_tremolo) | External Libraries | AOSP external/tremolo carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`external_wpa_supplicant_8`](https://github.com/ExpressiveOS/external_wpa_supplicant_8) | External Libraries | AOSP external/wpa_supplicant_8 carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`hardware_nxp_nfc`](https://github.com/ExpressiveOS/hardware_nxp_nfc) | Hardware & HAL Interfaces | AOSP hardware/nxp/nfc carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`hardware_nxp_secure_element`](https://github.com/ExpressiveOS/hardware_nxp_secure_element) | Hardware & HAL Interfaces | AOSP hardware/nxp/secure_element carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`hardware_st_nfc`](https://github.com/ExpressiveOS/hardware_st_nfc) | Hardware & HAL Interfaces | AOSP hardware/st/nfc carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_apps_Contacts`](https://github.com/ExpressiveOS/packages_apps_Contacts) | Apps | AOSP packages/apps/Contacts carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_apps_ContactsPicker`](https://github.com/ExpressiveOS/packages_apps_ContactsPicker) | Apps | AOSP packages/apps/ContactsPicker carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_modules_IntentResolver`](https://github.com/ExpressiveOS/packages_modules_IntentResolver) | Mainline Modules | AOSP packages/modules/IntentResolver carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_modules_NeuralNetworks`](https://github.com/ExpressiveOS/packages_modules_NeuralNetworks) | Mainline Modules | AOSP packages/modules/NeuralNetworks carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_modules_Nfc`](https://github.com/ExpressiveOS/packages_modules_Nfc) | Mainline Modules | AOSP packages/modules/Nfc carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_modules_Profiling`](https://github.com/ExpressiveOS/packages_modules_Profiling) | Mainline Modules | AOSP packages/modules/Profiling carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_modules_Telephony`](https://github.com/ExpressiveOS/packages_modules_Telephony) | Mainline Modules | AOSP packages/modules/Telephony carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_modules_Uwb`](https://github.com/ExpressiveOS/packages_modules_Uwb) | Mainline Modules | AOSP packages/modules/Uwb carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_modules_adb`](https://github.com/ExpressiveOS/packages_modules_adb) | Mainline Modules | AOSP packages/modules/adb carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_providers_DownloadProvider`](https://github.com/ExpressiveOS/packages_providers_DownloadProvider) | Content Providers | AOSP packages/providers/DownloadProvider carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_services_BuiltInPrintService`](https://github.com/ExpressiveOS/packages_services_BuiltInPrintService) | System Services | AOSP packages/services/BuiltInPrintService carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_services_Iwlan`](https://github.com/ExpressiveOS/packages_services_Iwlan) | System Services | AOSP packages/services/Iwlan carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`packages_services_Mms`](https://github.com/ExpressiveOS/packages_services_Mms) | System Services | AOSP packages/services/Mms carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`system_gsid`](https://github.com/ExpressiveOS/system_gsid) | System Daemons & SEPolicy | AOSP system/gsid carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`system_libfmq`](https://github.com/ExpressiveOS/system_libfmq) | System Daemons & SEPolicy | AOSP system/libfmq carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`system_libufdt`](https://github.com/ExpressiveOS/system_libufdt) | System Daemons & SEPolicy | AOSP system/libufdt carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`system_netd`](https://github.com/ExpressiveOS/system_netd) | System Daemons & SEPolicy | AOSP system/netd carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |
| [`trusty_user_base`](https://github.com/ExpressiveOS/trusty_user_base) | Core Runtime & Build System | AOSP trusty/user/base carrying monthly Android Security Bulletin (ASB) patches for ExpressiveOS 2.0 |

</details>

### Archived / Legacy EOS 1.x (18) — [`topic:eos-legacy-1x`](https://github.com/orgs/ExpressiveOS/repositories?q=topic%3Aeos-legacy-1x)

<details>
<summary>Show all 18 archived EOS 1.x repositories (scheduled for <code>ExpressiveOS-Legacy</code>)</summary>

| Repository | Parent Function | Description |
|---|---|---|
| [`OTA`](https://github.com/ExpressiveOS/OTA) | Manifest & Infrastructure | [Legacy] Archived Evolution X OTA repo (live EOS OTA feed: denson9874/expressiveos_ota) |
| [`device_evolution_sepolicy`](https://github.com/ExpressiveOS/device_evolution_sepolicy) | Device Trees | [Legacy EOS 1.x] Archived Evolution/Lineage SELinux policy (replaced by vendor_expressiveos) |
| [`external_piex`](https://github.com/ExpressiveOS/external_piex) | External Libraries | [Legacy EOS 1.x] Archived external/piex fork (unmodified AOSP used in EOS 2.0) |
| [`frameworks_opt_net_wifi`](https://github.com/ExpressiveOS/frameworks_opt_net_wifi) | Android Frameworks | [Legacy EOS 1.x] Archived frameworks/opt/net/wifi fork (dropped in EOS 2.0) |
| [`hardware_qcom_display`](https://github.com/ExpressiveOS/hardware_qcom_display) | Hardware & HAL Interfaces | [Legacy EOS 1.x] Archived Qualcomm sm8150 display HAL fork (unused on Pixel/EOS 2.0) |
| [`kernel_configs`](https://github.com/ExpressiveOS/kernel_configs) | Kernel Configs | [Legacy EOS 1.x] Archived kernel/configs fork (unmodified AOSP used in EOS 2.0) |
| [`lineage-sdk`](https://github.com/ExpressiveOS/lineage-sdk) | Legacy SDK | [Legacy EOS 1.x] Archived Lineage SDK fork (removed in pure-AOSP EOS 2.0) |
| [`packages_apps_FaceUnlock`](https://github.com/ExpressiveOS/packages_apps_FaceUnlock) | Apps | [Legacy EOS 1.x] Archived FaceUnlock app fork (dropped in EOS 2.0) |
| [`packages_apps_LineageParts`](https://github.com/ExpressiveOS/packages_apps_LineageParts) | Apps | [Legacy EOS 1.x] Archived LineageParts app fork (removed in pure-AOSP EOS 2.0) |
| [`packages_apps_SetupWizard`](https://github.com/ExpressiveOS/packages_apps_SetupWizard) | Apps | [Legacy EOS 1.x] Archived Lineage SetupWizard fork (replaced by Google SUW in EOS 2.0) |
| [`packages_apps_Stk`](https://github.com/ExpressiveOS/packages_apps_Stk) | Apps | [Legacy EOS 1.x] Archived SIM Toolkit fork (unmodified AOSP used in EOS 2.0) |
| [`packages_modules_Permission`](https://github.com/ExpressiveOS/packages_modules_Permission) | Mainline Modules | [Legacy EOS 1.x] Archived Permission module fork (unmodified AOSP used in EOS 2.0) |
| [`packages_resources_apps`](https://github.com/ExpressiveOS/packages_resources_apps) | Apps | [Legacy EOS 1.x] Archived packages/resources/apps fork (dropped in EOS 2.0) |
| [`system_libhwbinder`](https://github.com/ExpressiveOS/system_libhwbinder) | System Daemons & SEPolicy | [Legacy EOS 1.x] Archived system/libhwbinder fork (unmodified AOSP used in EOS 2.0) |
| [`system_media`](https://github.com/ExpressiveOS/system_media) | System Daemons & SEPolicy | [Legacy EOS 1.x] Archived system/media fork (unmodified AOSP used in EOS 2.0) |
| [`system_memory_libmeminfo`](https://github.com/ExpressiveOS/system_memory_libmeminfo) | System Daemons & SEPolicy | [Legacy EOS 1.x] Archived system/memory/libmeminfo fork (unmodified AOSP used in EOS 2.0) |
| [`system_vold`](https://github.com/ExpressiveOS/system_vold) | System Daemons & SEPolicy | [Legacy EOS 1.x] Archived system/vold fork (unmodified AOSP used in EOS 2.0) |
| [`vendor_evolution`](https://github.com/ExpressiveOS/vendor_evolution) | Vendor, GMS, Themes & Overlays | [Legacy EOS 1.x] Archived vendor/lineage base (replaced by vendor_expressiveos in EOS 2.0) |

</details>

---
*This directory is generated by `expressiveos-cheetah/sources/eos-org-organize.py` in `denson9874/Denson9874-Device-Central`.*
