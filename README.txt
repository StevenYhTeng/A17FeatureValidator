================================================================================
HP ANDROID 17 POS & TABLET VALIDATOR (A17_POS_Validator)
README & BILINGUAL RELEASE NOTES (ENGLISH / 繁體中文)
================================================================================

Latest Version / 最新版本 : v1.3.1 (versionCode: 8)
Package Name / 套件名稱   : com.tpm.a17validator
Target SDK / 目標版本     : Android 17 (API Level 37.0) | Min SDK: API 29
Target Hardware / 適用硬體: HP Commercial POS Terminals & Enterprise Tablets
Copyright / 版權宣告      : 2026 copyright @HP
Developer / 開發者        : Steven Teng (HP Commercial POS QA Engineering)

================================================================================
1. OVERVIEW / 專案簡介
================================================================================

[English]
HP Android 17 POS & Tablet Validator is a standalone Android diagnostic APK
engineered for QA teams, ODMs, and TPMs to verify Android 17 (API 37) platform
behavior changes on commercial POS systems and enterprise tablets. Built with
pure Android SDK + Java (zero external dependencies), it features a plain-
language English UI, high-contrast dual tabs (Dashboard & Functional Tests),
1-Click sequential auto-testing with 10-second error dialogs, a mandatory
pre-test permission gate, and xTS-style HTML report export & preview.

[繁體中文]
HP Android 17 POS & 平板驗證工具 (A17_POS_Validator) 是專為商用 POS 終端機與
企業平板打造的獨立測試 APK，供 QA、ODM 與 TPM 驗證 Android 17 (API 37) 系統
行為變更。採用純 Android SDK + Java 零依賴架構，內建白話全英文介面、高對比雙
分頁（總覽儀表板／功能測試）、一鍵全測與 10 秒倒數錯誤視窗、測試前強制權限閘門，
以及可匯出預覽的 xTS 風格 HTML 驗證報告。

================================================================================
2. VALIDATION MODULES / 內建 8 大驗證項目
================================================================================

[Peripherals / 外接設備]
  1. USB Scanner & Card Reader Access
     - Enumerates USB/HID devices & checks Android 17 ACCESS_HID permission
       (auto-adapts cleanly on Android 16 / API 36).
  2. Checkout Cart Anti-Reset (Hotplug)
     - Verifies USB keyboard/scanner/MSR hotplug preserves checkout cart state
       without recreating Activity (via onConfigurationChanged + USB Broadcast).
  3. Bluetooth Printer & Power-Loss Guard
     - Cancels discovery, prioritizes paired SPP (00001101-...) printers, and
       validates BluetoothSocket RFCOMM behavior.

[Store Network / 門市網路]
  4. Store LAN Receipt Printer Connection
     - Tests TCP connectivity to local LAN printers/KDS and Android 17
       ACCESS_LOCAL_NETWORK permission (includes local IP display & quick-fill).

[Network Security / 網路安全]
  5. Secure Certificate & Intranet HTTPS
     - Validates Android 17 default Certificate Transparency (CT) enforcement.
  6. Work & Personal Profile Isolation
     - Local 127.0.0.1:8888 host/client to verify cross-profile loopback block.

[Display & Window / 螢幕視窗]
  7. Large-Screen Adaptive Layout & Keyboard
     - Portrait-lock lab verifying sw>=600dp full-screen override & IME reset.
  8. Floating Picture-in-Picture Window
     - Verifies interactive PiP support and floating window switching.

================================================================================
3. INSTALLATION & ADB COMMANDS / 安裝與 ADB 操作指令
================================================================================

* Signing Note: Starting from v1.2.1, all APKs use a fixed Google Drive
  keystore (tpm_a17_validator.jks). If upgrading from v1.2.0 or earlier, run
  'adb uninstall' once first. From v1.2.1 onward, use 'adb install -r -t'.

  # First-time cleanup when upgrading from v1.2.0 or older:
  adb uninstall com.tpm.a17validator

  # Install or overwrite-upgrade (v1.2.1 -> v1.3.1+):
  adb install -r -t A17_POS_Validator_v1.3.1.apk

  # Optional: Install into Work Profile (User 10) for isolation testing:
  adb install --user 10 -r -t A17_POS_Validator_v1.3.1.apk

  # Launch App:
  adb shell am start -n com.tpm.a17validator/.MainActivity

  # Remote 1-Click Full Validation (auto_mode: all | hid | lan | ct | loopback | export):
  adb shell am start -n com.tpm.a17validator/.MainActivity --es auto_mode all
  adb shell am start -n com.tpm.a17validator/.MainActivity --es auto_mode export

  # Pull latest xTS HTML Report to PC:
  adb pull /sdcard/Android/data/com.tpm.a17validator/files/Documents/HP_A17_xTS_Report_latest.html .

* Easter Egg: Tap the top header bar or bottom-right "2026 copyright @HP"
  5 times to unlock the developer Easter Egg (Steven Teng).

================================================================================
4. RELEASE NOTES / 版本更新日誌
================================================================================
(Covers all 7 release APKs: v1.0.0, v1.0.1, v1.0.2, v1.1.0, v1.2.0, v1.2.1,
v1.3.1. Internal v1.3.0 was consolidated directly into v1.3.1.)

--------------------------------------------------------------------------------
v1.3.1 (versionCode: 8) — Latest Stable Release
--------------------------------------------------------------------------------
[English]
+ Added mandatory blocking Permission Gate before running tests; stays on
  screen until user grants all OS-supported runtime permissions, with an
  'Open App Settings' shortcut and automatic re-check on onResume().
+ Added OS-aware runtime permission detection (PackageManager.getPermissionInfo)
  so Android 17-only permissions (ACCESS_HID / ACCESS_LOCAL_NETWORK) adapt
  safely on Android 16 (API 36) without infinite deadlocks.
+ Added USB BroadcastReceiver (ACTION_USB_DEVICE_ATTACHED / DETACHED) and a
  20s interactive hotplug prompt in 1-Click Auto Suite to detect non-keyboard
  USB peripherals (MSR, raw HID, USB printers).
+ Added live local IPv4 address in the status console and a 'Use Local Subnet
  .1:80' quick-fill button.
* Improved Bluetooth RFCOMM check to cancel discovery and prioritize paired
  devices advertising standard SPP UUID (00001101-...).
* Fixed false Activity recreation failure by replacing static onCreateCount
  with session-scoped savedInstanceState tracking.
* Fixed WebView xTS report preview height collapse on large screens (set to
  65% screen height) and deferred ADB Intent execution until GDPR acceptance.

[繁體中文]
+ 新增測試前強制「權限閘門」，未允許所有系統支援權限前持續停留，並提供
  Open App Settings 跳轉與返回自動重檢。
+ 新增 OS 動態權限偵測，在 Android 16 (API 36) 裝置上自動相容 A17 專屬權限
  (ACCESS_HID / ACCESS_LOCAL_NETWORK)，避免無限卡死。
+ 新增系統 USB 插拔廣播與一鍵全測 20 秒互動式熱插拔視窗，完整支援非鍵盤類
  USB 外設（MSR 讀卡機、掃碼槍、USB 出單機）。
+ 狀態列即時顯示本機 IPv4 位址，並新增 Use Local Subnet .1:80 快速填入鈕。
* 優化藍牙 RFCOMM 測試：連線前先取消掃描，並優先連線支援標準 SPP UUID 的裝置。
* 修正 static onCreateCount 在重開 App 時誤判 Activity 重建的 Bug。
* 修正大螢幕 WebView 預覽報告高度塌陷（固定 65% 高度），並修正 GDPR 同意視窗
  與 ADB 遠端啟動指令的衝突。

--------------------------------------------------------------------------------
v1.2.1 (versionCode: 6)
--------------------------------------------------------------------------------
[English]
+ Integrated persistent Google Drive fixed Keystore (tpm_a17_validator.jks)
  into debug & release build types in app/build.gradle.
+ Added automated apksigner certificate verification in the Colab build step.
* Fixed INSTALL_FAILED_UPDATE_INCOMPATIBLE signature conflicts across Colab
  sessions, enabling direct 'adb install -r' overwrite upgrades.

[繁體中文]
+ 導入 Google Drive 固定 Keystore 簽章金鑰 (tpm_a17_validator.jks)，綁定至
  debug 與 release 建置類型。
+ Colab 打包流程加入 apksigner 憑證指紋自動驗證。
* 解決每次 Colab 重置導致隨機簽章衝突 (INSTALL_FAILED_UPDATE_INCOMPATIBLE)，
  之後改版皆可直接 adb install -r 覆蓋安裝。

--------------------------------------------------------------------------------
v1.2.0 (versionCode: 5)
--------------------------------------------------------------------------------
[English]
* Full English localization across all UI tabs, buttons, logs, dialogs,
  Easter Egg, and exported xTS HTML reports.
+ Added 1-Click Full Validation ('Run All Tests') sequential auto-runner and
  remote ADB trigger '--es auto_mode all'.
+ Added detailed error logging plus a 10-second auto-countdown error dialog
  ('Continue (10s)') on failure: tap Continue immediately or auto-advance
  after 10 seconds.

[繁體中文]
* 全程式改為白話英文介面（含分頁、按鈕、狀態列、紀錄、彩蛋與 xTS 報告）。
+ 新增一鍵全測 (Run All Tests) 循序自動執行所有功能，並支援 --es auto_mode all。
+ 測試出錯時完整寫入 Log 並彈出 10 秒倒數錯誤對話框；按 Continue 立即繼續，
  或等待 10 秒自動關閉並執行下一項測試。

--------------------------------------------------------------------------------
v1.1.0 (versionCode: 4)
--------------------------------------------------------------------------------
[English]
+ Added high-contrast dual-tab navigation ('Dashboard Overview' vs.
  'Functional Tests') with clear active/inactive color distinction.
+ Added real-time Dashboard with pass rate progress bar, 4 KPI cards, and
  traffic-light feature status list.
+ Added persistent bottom 'Export xTS Report (HTML)' button saving CTS/VTS-
  style HTML reports to Downloads and app Documents with in-app preview.
* Removed all engineering test case IDs (TC-*) in favor of user-friendly names.

[繁體中文]
+ 新增高對比雙分頁介面（總覽儀表板／執行功能測試），以鮮明青綠底＋金黃底線
  與淺灰底清楚區分當前分頁。
+ 新增即時總覽儀表板，顯示通過率進度條、4 格統計卡與逐項紅綠燈狀態清單。
+ 底部常駐「匯出 xTS 測試報告 (HTML)」按鈕，產出 xTS 風格報表並支援現場預覽。
* 全面移除工程測項編號 (TC-*)，改用小白可理解的白話名稱。

--------------------------------------------------------------------------------
v1.0.2 (versionCode: 3)
--------------------------------------------------------------------------------
[English]
+ Generated and bound custom HP x Android 17 launcher icon (ic_launcher.png
  and ic_launcher_round.png).
+ Added bottom-right '2026 copyright @HP' notice.
+ Added developer Easter Egg (5 taps on header or copyright unlocks
  "Steven Teng").

[繁體中文]
+ 繪製並綁定專屬 HP x Android 17 高解析度 ICON（含標準與圓形圖標）。
+ 程式右下角加上 2026 copyright @HP 版權宣告。
+ 新增開發者彩蛋：連點頂部標題或右下角版權 5 次跳出開發者是 Steven Teng。

--------------------------------------------------------------------------------
v1.0.1 (versionCode: 2)
--------------------------------------------------------------------------------
[English]
* Fixed startup crash (ClassNotFoundException: MainActivity) caused by
  missing classes.dex under AGP 8.5.2 and Android 17 'platforms;android-37.0'.
* Upgraded Colab toolchain to AGP 8.13.0 / Gradle 8.13 with minorApiLevel = 0,
  forced clean builds, and automated post-build DEX class verification.
+ Added setFitsSystemWindows(true) edge-to-edge inset protection.

[繁體中文]
* 修正開啟閃退問題 (ClassNotFoundException: MainActivity)，解決 AGP 8.5.2 與
  android-37.0 命名差異導致的空殼 APK (缺少 classes.dex) 問題。
* 升級 Colab 工具鏈至 AGP 8.13.0 / Gradle 8.13 (minorApiLevel = 0)，加入強制
  clean 編譯與打包後自動驗明 classes.dex。
+ 加入 setFitsSystemWindows(true) 系統列邊距保護。

--------------------------------------------------------------------------------
v1.0.0 (versionCode: 1)
--------------------------------------------------------------------------------
[English]
+ Initial standalone Android 17 (API 37) POS & Tablet validator APK built
  with pure Android SDK + Java (zero external dependencies).
+ Included USB Raw HID scan, hotplug cart anti-reset, LAN printer socket,
  HTTPS CT check, 127.0.0.1:8888 cross-profile loopback, Bluetooth RFCOMM,
  Portrait-lock Large-Screen Lab, PiP, GDPR dialog, and ADB Intent bridge.

[繁體中文]
+ 首次發布純 Android SDK + Java 零依賴之 Android 17 (API 37) POS 與平板驗證工具。
+ 內建 USB Raw HID、熱插拔購物車、區網出單機、HTTPS 憑證、跨 Profile 環回、
  藍牙 RFCOMM、強制直向大螢幕檢查頁、PiP、GDPR 聲明與 ADB 遠端連動介面。

================================================================================
2026 copyright @HP
================================================================================
