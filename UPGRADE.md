# Flutter 3.38.8 → 3.50.2 Upgrade Report

- **Upstream repository:** `RIP-Comm/sossoldi`
- **Starting commit:** `af61f3d2240dbddcf98da27caaf0895e675fc1ea` (`Feat/simplify csv import (#582)`)
- **Upgrade branch:** `upgrade/flutter-3.50.2` (on fork `areeg-ad/sossoldi`)
- **Target SDK:** Flutter `3.50.2` (Dart `3.14.2`) via FVM

---

## Before vs. After Summary

Note: Generated Riverpod/Freezed/JsonSerializable files (`.g.dart`, `.freezed.dart`) are not committed in this repository; both baselines ran `dart run build_runner build --delete-conflicting-outputs` first (matching `.github/workflows/ci-cd.yml`).

| Check | Before (Flutter `3.38.8` / Dart `3.10.7`) | Mid-upgrade (Flutter `3.50.2`, pre-fix) | After (Flutter `3.50.2` / Dart `3.14.2`) |
| --- | --- | --- | --- |
| `flutter analyze` | `No issues found!` | 135 issues (14 errors, 2 warnings, 119 infos) | `No issues found!` |
| `flutter test --concurrency=1` | 317 passed, 0 failed | 314 passed, 3 failed | 317 passed, 0 failed |
| `flutter build apk --debug --flavor default` | — | Failed (AGP 9 DSL / Dart API breaks) | Built `app-default-debug.apk` |
| `flutter build ios --no-codesign` | — | — | Built `Runner.app` (29.9MB) |
| `pod install --repo-update` (macOS) | — | Failed (iOS 13.0 < Flutter min 15.0) | Succeeded (`platform :ios, '15.0'`) |

---

## Commits & Upgrade Steps

1. **Pin Flutter 3.50.2** (`d97ddd1`)
   - Updated `.fvmrc` from `3.38.8` to `3.50.2`.
   - `.github/workflows/ci-cd.yml` and `.github/workflows/publish-release.yml` both read `.fvmrc` via `kuhnroyal/flutter-fvm-config-action/config@v3`, so no workflow pin edit was needed.

2. **Dependency Upgrades (grouped)**
   - **Group 1 — Analyzer, Codegen & Test Tooling** (`68b8569`):
     - `analyzer`: `^8.4.0` → `^14.8.0`, `analyzer_plugin`: `^0.13.1` → `^0.14.21`, `freezed`: `^3.2.3` → `^4.0.3`, `test`: `^1.26.3` → `^1.32.0` (required to resolve `flutter_test`'s SDK-pinned `matcher: 0.12.20` and `test_api: 0.7.14`).
     - Regenerated all 44 `build_runner` outputs (`riverpod_generator`, `freezed`, `json_serializable`).
   - **Group 2 — Storage, Database & Auth/Crypto** (`673454b`):
     - `dart_jsonwebtoken`: `^2.14.0` → `^3.4.2`, `flutter_secure_storage`: `^9.2.0` → `^10.3.4` (held below `11.x` until `file_picker` bumped `win32` to `^6.0.1`), plus `sqflite`, `sqflite_common_ffi`, `shared_preferences`, `local_auth`.
   - **Group 3 — Platform & Device Plugins** (`289fc5a`):
     - `app_links`: `^6.3.0` → `^7.2.2`, `device_info_plus`: `^12.3.0` → `^13.3.0`, `file_picker`: `^10.3.10` → `^13.6.3`, `flutter_local_notifications`: `^20.0.0` → `^23.2.0`, `flutter_secure_storage`: `^10.3.4` → `^11.2.0`, `package_info_plus`: `^9.0.0` → `^10.2.2`, `permission_handler`: `^12.0.1` → `^13.1.1`, `timezone`: `^0.10.1` → `^0.11.2`.
   - **Group 4 — UI, Parsing & Utilities** (`c7dcb4a`):
     - `csv`: `^6.0.0` → `^8.1.0`, `cupertino_icons`: `^1.0.8` → `^2.0.0`, `xml`: `^6.6.1` → `^7.2.0`, `font_awesome_flutter`: `^10.12.0` → `^11.0.0`, plus compatible updates (`fl_chart`, `http`, `archive`, `image`, `build_runner`).
     - Regenerated all 44 `build_runner` outputs.

3. **Android Build Upgrade** (`589cd7f`)
   - Gradle: `8.14` → `9.5.0` (`android/gradle/wrapper/gradle-wrapper.properties`)
   - AGP: `8.11.1` → `9.3.1` (`android/settings.gradle.kts`)
   - Kotlin Gradle Plugin: `2.2.20` → `2.4.20` (`android/settings.gradle.kts`)
   - Added `android.builtInKotlin=false` and `android.newDsl=false` via Flutter's migrator (`android/gradle.properties`).
   - Migrated `kotlinOptions { jvmTarget = ... }` to top-level `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }`, replaced deprecated `proguard-android.txt` with `proguard-android-optimize.txt`, and set `compileSdk = 37` (required by `flutter_local_notifications` and `permission_handler_android`) in `android/app/build.gradle.kts`.
   - Verified `flutter build apk --debug --flavor default` succeeds.

4. **iOS Podfile, Pods & Build** (`8c4f26c` + iOS SPM update)
   - Bumped `platform :ios` and `IPHONEOS_DEPLOYMENT_TARGET` from `13.0` to `15.0` in `ios/Podfile` (Flutter 3.50.2 requires iOS 15.0+).
   - Ran `flutter precache --ios` and `pod install --repo-update` on macOS (Xcode 26.2, CocoaPods 1.16.2).
   - Verified `flutter build ios --no-codesign` succeeded (`build/ios/iphoneos/Runner.app`, 29.9MB), including Flutter's Swift Package Manager integration and `AppFrameworkInfo.plist` update to iOS 15.0.

---

## What Broke & How It Was Fixed (`347c56e`)

### Package API Breaking Changes
- **`csv` `8.1.0`**: Removed `CsvToListConverter` and `ListToCsvConverter`. Replaced with `Csv(...).decode(...)` in `lib/services/backup/money_manager_converter.dart` and `lib/services/backup/sossoldi_csv_reader.dart` (with `autoDetect: false` when passing `_delimiter(content)`), and `Csv().encode(allData)` in `lib/services/database/sossoldi_database.dart`.
- **`file_picker` `13.6.3`**: Removed `FilePicker.platform` and `FilePickerResult`. Replaced with `FilePicker.pickFile(...)` (returns `PlatformFile?`) and `FilePicker.saveFile(...)` (returns `Uri?`) in `lib/services/backup/backup_file_picker.dart`.
- **`flutter_secure_storage` `11.2.0`**: Removed `AndroidOptions(encryptedSharedPreferences: true)`. Replaced with `AndroidOptions()` in `lib/services/banking/enable_banking/enable_banking_credentials_store.dart`.
- **`font_awesome_flutter` `11.0.0`**: Changed icon data type from `IconData` to `FaIconData`. Updated `_platformIcon` return type in `lib/pages/settings/infos/collaborators_page.dart`.
- **`analyzer` `14.8.0`**: Replaced `NamedExpression` with `NamedArgument` (`parent.name.lexeme`) in `test/l10n/hardcoded_strings_test.dart`.
- **`timezone` `0.11.2`**: `tz.getLocation('UTC')` threw `Location with the name "UTC" doesn't exist` in `test/services/banking/enable_banking_api_test.dart`; updated to use `tz.UTC` for `'UTC'`.

### Flutter `3.50.2` Framework & Deprecation Fixes
- **`ListTile` inside `ColoredBox` assertion**: Two tests in `test/widget/create_transaction_page_test.dart` failed with `ListTile background color or ink splashes may be invisible` because `CreateTransactionPage` wrapped `DetailsListTile` in `Container(color: ...)`. Changed `Container` to `Material(color: ...)` in `lib/pages/transactions/create_transaction/create_transaction_page.dart`.
- **`package:material_ui` / `package:cupertino_ui` migration**: Flutter 3.47+ deprecated `package:flutter/material.dart` and `package:flutter/cupertino.dart` in favor of `package:material_ui/material_ui.dart` and `package:cupertino_ui/cupertino_ui.dart`. Applied `dart fix --apply` across `lib/` and `test/` and added `material_ui` and `cupertino_ui` to `pubspec.yaml`.
- **`ReorderableListView.onReorder` → `onReorderItem`**: Migrated `account_list_page.dart` and `category_list_page.dart` to `onReorderItem` and removed the manual `if (oldIndex < newIndex) newIndex -= 1;` adjustment from `accounts_provider.dart` and `categories_provider.dart` (since `onReorderItem` adjusts `newIndex` automatically).
- Ran `dart format .` so formatting matches CI requirements.

---

## Verification

- Android: `flutter build apk --debug --flavor default` succeeded; app run on an emulator (dashboard, new transaction, graphs, accounts reorder persisted, import/export screen opens).
- iOS: `pod install --repo-update` succeeded; `flutter build ios --no-codesign` built `Runner.app` (29.9MB); debug app launched on the iPhone 16 Pro simulator (onboarding, dashboard, new transaction, graphs, accounts reorder, import/export screen opens). Physical devices and signed/store builds not run.
- Not run: CSV import/export end to end, physical devices, signed/store builds.
- Screenshots use the app's demo data (see [`screenshots/`](screenshots/)).
