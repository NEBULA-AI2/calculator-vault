# Calculator Vault (Native Android - Kotlin + Jetpack Compose)

An original, privacy-first native Android vault disguised as a working calculator. Entering your secret 4-digit PIN followed by `=` unlocks the encrypted vault.

## Features
- Working `BigDecimal` calculator (`+`, `-`, `×`, `÷`, `%`, `±`, decimals, clear, backspace)
- First-run onboarding + 4-digit PIN creation on the calculator + Security Question recovery + optional Fake Decoy PIN
- Photo & Video Vault with Tink (`AES256_GCM_HKDF_4KB`) + Android Keystore encryption, private folders, zoomable image viewer, Media3 streaming video player, Recycle Bin, unhide/export, and Share-to-Vault
- App Locker with AccessibilityService + UsageStatsManager fallback, PIN/Pattern/Biometric lock screen, CameraX Intruder Selfie, WhatsApp chat lock, and configurable relock policies
- Hide Apps in-app launcher grid with honest Android guide
- Hide App Notifications (`NotificationListenerService`) with encrypted inbox
- Private Notes & Private Contacts (encrypted Room database)
- Settings: Dark/Light/System theme, English & Hindi localization, Lock-on-background timer, and DeviceAdmin Prevent Uninstall
- Anchored Google AdMob test banner ads inside vault screens only

## Build Instructions (GitHub Actions / CLI)
Push this repository to GitHub and `.github/workflows/build.yml` will build `app/build/outputs/apk/debug/app-debug.apk` automatically using `gradle assembleDebug`.
