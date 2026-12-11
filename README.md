# HP Android 17 POS & Tablet Validator (`A17_POS_Validator`)

**Bilingual Documentation & Release Notes (English / 繁體中文)**  
**Latest Version / 最新版本:** `v1.3.1` (`versionCode: 8`)  
**Package Name / 套件名稱:** `com.tpm.a17validator`  
**Target SDK / 目標版本:** Android 17 (API Level 37.0) | **Min SDK:** Android 10 (API 29)  
**Target Hardware / 適用硬體:** HP Commercial POS Terminals & Enterprise Tablets  
**Copyright / 版權宣告:** `2026 copyright @HP`

---

## 1. Overview / 專案簡介

### English
**HP Android 17 POS & Tablet Validator** is a standalone Android diagnostic APK engineered for QA teams, ODMs, and Test Program Managers (TPMs) to validate Android 17 (API 37) platform behavior changes on commercial POS systems and enterprise tablets. Built with zero external library dependencies for rapid Google Colab compilation, it provides an intuitive, jargon-free interface, a real-time Dashboard, 1-Click sequential auto-testing, mandatory permission enforcement, and xTS-style HTML compliance report generation.

### 繁體中文
**HP Android 17 POS & 平板驗證工具（`A17_POS_Validator`）** 是一款專為商用 POS 終端機與企業平板設計的獨立測試 APK，供 QA 團隊、ODM 與 TPM 驗證 Android 17（API 37）核心系統行為變更。工具採零外部依賴架構以便於 Google Colab 快速編譯打包，並提供小白友善的全英文介面、即時總覽儀表板、一鍵全測自動化引擎、測試前強制權限閘門，以及可匯出預覽的 xTS 風格 HTML 驗證報告。

---

## 2. Core Features / 核心功能

| Module / 模組 | Feature Name / 測試項目 | Validation Focus / 驗證重點 |
| :--- | :--- | :--- |
| **Peripherals** | USB Scanner & Card Reader Access | Validates USB HID device enumeration and Android 17 `ACCESS_HID` runtime permission (auto-adapts on Android 16). |
| **Peripherals** | Checkout Cart Anti-Reset (Hotplug) | Verifies USB peripheral hotplug (`onConfigurationChanged` & USB attach/detach broadcast) preserves checkout state without Activity recreation. |
| **Peripherals** | Bluetooth Printer & Power-Loss Guard | Prioritizes paired SPP (`00001101-...`) Bluetooth receipt printers and validates RFCOMM `InputStream` handling. |
| **Store Network** | Store LAN Receipt Printer Connection | Tests TCP socket connectivity to local LAN printers/KDS and validates Android 17 `ACCESS_LOCAL_NETWORK` permission. |
| **Network Security** | Secure Certificate & Intranet HTTPS | Validates Android 17 default Certificate Transparency (CT) enforcement against public CAs and internal private CAs. |
| **Network Security** | Work & Personal Profile Isolation | Tests `127.0.0.1:8888` loopback host/client communication to verify cross-profile network isolation. |
| **Display & Window** | Large-Screen Adaptive Layout & Keyboard | Verifies `sw >= 600dp` mandatory adaptive override (ignoring portrait lock, zero letterboxing) and rotation IME reset. |
| **Display & Window** | Floating Picture-in-Picture Window | Verifies desktop/tablet interactive Picture-in-Picture (PiP) capability and window switching. |

### Key Capabilities / 特色功能
* **High-Contrast Dual Tabs / 高對比雙分頁：** `Dashboard Overview` (real-time pass rate progress bar, KPI cards, per-item status badges) & `Functional Tests`.
* **1-Click Full Validation / 一鍵全測：** Runs all 8 checks sequentially. On any error, logs full details and opens a **10-second auto-countdown error dialog** with a `Continue` button.
* **Mandatory Permission Gate / 強制權限閘門：** Prompts for required OS-supported runtime permissions before starting tests and stays until granted (includes `Open App Settings` shortcut).
* **xTS-Style HTML Report / xTS 報告匯出：** Persistent bottom button exports a CTS/VTS-style HTML report to `Downloads` and app `Documents` with built-in WebView preview.
* **GDPR & Branding / 隱私聲明與品牌元素：** Mandatory on-launch privacy consent dialog, custom HP × Android 17 launcher icon, `2026 copyright @HP` footer, and developer Easter Egg (tap the top header or bottom-right copyright 5 times).

---

## 3. Installation & ADB Usage / 安裝與 ADB 操作指令

### Install / Upgrade (安裝與覆蓋升級)
> **Note / 注意：** Starting from `v1.2.1`, all builds are signed with a persistent fixed keystore (`tpm_a17_validator.jks`). If upgrading from `v1.2.0` or earlier (random Colab debug keys), run `adb uninstall` once first. From `v1.2.1` onward, direct `-r` overwrite upgrades work seamlessly.

```bash
# First-time switch from v1.2.0 or earlier (首次從 v1.2.0 或更早版本切換需先移除一次)
adb uninstall com.tpm.a17validator

# Install or seamlessly upgrade v1.2.1 -> v1.3.1+ (安裝或覆蓋升級)
adb install -r -t A17_POS_Validator_v1.3.1.apk

# Optional: Install into Work Profile (User 10) for cross-profile isolation testing
adb install --user 10 -r -t A17_POS_Validator_v1.3.1.apk

# Launch the app (啟動程式)
adb shell am start -n com.tpm.a17validator/.MainActivity
```

### Remote Automation & Report Retrieval (遠端連動與報告拉取)
```bash
# Trigger 1-Click Full Validation remotely (遠端觸發一鍵全測)
adb shell am start -n com.tpm.a17validator/.MainActivity --es auto_mode all

# Trigger specific module checks: hid | lan | ct | loopback | export
adb shell am start -n com.tpm.a17validator/.MainActivity --es auto_mode hid
adb shell am start -n com.tpm.a17validator/.MainActivity --es auto_mode export

# Pull the latest xTS HTML report to PC (將最新 xTS 報告拉回電腦)
adb pull /sdcard/Android/data/com.tpm.a17validator/files/Documents/HP_A17_xTS_Report_latest.html .
```

---

## 4. Release Notes / 版本更新日誌

*(Versions correspond to the official APK release archive: `v1.0.0`, `v1.0.1`, `v1.0.2`, `v1.1.0`, `v1.2.0`, `v1.2.1`, `v1.3.1`. Note: internal `v1.3.0` was consolidated directly into `v1.3.1`.)*

### v1.3.1 (`versionCode: 8`) — Latest Stable Release
**English**
* **Added:** Mandatory blocking **Permission Gate** prior to test execution; stays on screen until all required permissions are granted, with an `Open App Settings` shortcut and automatic re-verification upon returning (`onResume`).
* **Added:** OS-aware runtime permission detection (`PackageManager.getPermissionInfo`) so Android 17-only permissions (`ACCESS_HID`, `ACCESS_LOCAL_NETWORK`) safely adapt on Android 16 (API 36) devices without deadlocking.
* **Added:** System USB `BroadcastReceiver` (`ACTION_USB_DEVICE_ATTACHED` / `DETACHED`) and a 20-second interactive hotplug wait dialog during 1-Click Auto Suite to detect non-keyboard USB peripherals (MSR, raw HID, USB printers).
* **Added:** Live device IPv4 display in the status console and a `Use Local Subnet .1:80` quick-fill helper button for LAN testing.
* **Improved:** Bluetooth RFCOMM test now cancels discovery before connecting and prioritizes paired devices advertising the standard SPP UUID (`00001101-...`).
* **Fixed:** Replaced `static int onCreateCount` with session-scoped `savedInstanceState` tracking to eliminate false Activity recreation failures across relaunches.
* **Fixed:** Resolved in-app xTS HTML `WebView` preview height collapse on large screens (set to 65% screen height) and deferred ADB Intent execution until after GDPR consent is accepted.

**繁體中文**
* **新增：** 測試前強制**權限閘門（Permission Gate）**；凡缺少系統執行期權限時強制停留至使用者按下允許，並內建 `Open App Settings` 跳轉與返回自動重檢機制。
* **新增：** OS 版本動態權限偵測（`PackageManager.getPermissionInfo`），於 Android 16（API 36）裝置執行時自動相容尚未定義的 A17 權限（`ACCESS_HID`、`ACCESS_LOCAL_NETWORK`），避免無限卡死。
* **新增：** 註冊系統 USB 插拔廣播（`ACTION_USB_DEVICE_ATTACHED` / `DETACHED`）並於一鍵全測加入 20 秒互動式熱插拔提示視窗，完整支援非鍵盤類 USB 外設（MSR、讀卡機、USB 出單機）。
* **新增：** 狀態列即時顯示裝置本機 IPv4 位址，並新增 `Use Local Subnet .1:80` 區網位址快速填入鈕。
* **最佳化：** 藍牙 RFCOMM 測試連線前主動取消掃描，並優先挑選支援標準印表機 SPP UUID（`00001101-...`）的已配對設備。
* **修正：** 將 `static int onCreateCount` 改為工作階段層級的 `savedInstanceState` 追蹤，徹底修正重開 App 時誤判 Activity 重建的 Bug。
* **修正：** 修正大螢幕上內建 `WebView` 預覽報告高度塌陷問題（固定為螢幕高度 65%），並修正 GDPR 同意視窗與 ADB 遠端啟動指令的彈窗衝突。

---

### v1.2.1 (`versionCode: 6`)
**English**
* **Added:** Persistent fixed Keystore signing (`tpm_a17_validator.jks` stored on Google Drive) bound to both `debug` and `release` build types in `app/build.gradle`.
* **Added:** Automated `apksigner verify --print-certs` validation step in the Colab build pipeline.
* **Fixed:** Eliminated `INSTALL_FAILED_UPDATE_INCOMPATIBLE` signature mismatch errors when rebuilding across Colab sessions, enabling direct `adb install -r` upgrades.

**繁體中文**
* **新增：** 導入 Google Drive 固定 Keystore 簽章金鑰（`tpm_a17_validator.jks`），統一綁定至 `debug` 與 `release` 建置類型。
* **新增：** Colab 打包流程加入 `apksigner` 憑證指紋自動驗證步驟。
* **修正：** 徹底解決每次重建 Colab 環境因隨機 `debug.keystore` 導致的 `INSTALL_FAILED_UPDATE_INCOMPATIBLE` 簽章衝突，支援 `adb install -r` 無痛覆蓋升級。

---

### v1.2.0 (`versionCode: 5`)
**English**
* **Changed:** Full English localization across all UI labels, tabs, dialogs, logs, Easter Egg, and exported xTS HTML reports.
* **Added:** **1-Click Full Validation (`Run All Tests`)** sequential runner executing all 8 functional checks automatically, plus remote ADB trigger `--es auto_mode all`.
* **Added:** Detailed error logging combined with a **10-second auto-countdown error dialog** (`Continue (10s)`) when any test fails, allowing immediate manual continuation or automatic progression after 10 seconds.

**繁體中文**
* **變更：** 全介面改為流暢白話英文（含所有分頁、按鈕、狀態列、紀錄、GDPR 聲明、彩蛋與匯出的 xTS HTML 報告）。
* **新增：** 功能測試頁頂部加入 **一鍵全測（`Run All Tests`）** 循序自動化執行引擎，並支援遠端指令 `--es auto_mode all`。
* **新增：** 測項失敗時除寫入詳細錯誤 Log 外，自動彈出 **10 秒倒數錯誤對話框**；使用者按下 `Continue` 可立即繼續，或於 10 秒後自動關閉並執行下一項測試。

---

### v1.1.0 (`versionCode: 4`)
**English**
* **Added:** High-contrast dual-tab UI (`Dashboard Overview` & `Functional Tests`) with distinct active/inactive color coding (bright teal + amber bottom bar vs. muted gray).
* **Added:** Real-time **Validation Dashboard** displaying overall pass rate progress bar, KPI summary cards (Total / Passed / Failed / Pending), and tappable status breakdown.
* **Added:** Persistent bottom **`Export xTS Report (HTML)`** button generating a CTS/VTS-style HTML report saved to `Downloads` and app `Documents`, with in-app HTML preview.
* **Changed:** Removed all technical test case IDs (`TC-*`) from the UI in favor of plain-language, beginner-friendly feature names.

**繁體中文**
* **新增：** 高對比雙分頁介面（總覽儀表板／執行功能測試），以亮青綠底＋金黃指示條與淺灰底強烈區分目前所在分頁。
* **新增：** 即時**總覽儀表板**，顯示整體通過率進度條、4 格統計卡片與各測項紅綠燈狀態清單。
* **新增：** 底部常駐 **`Export xTS Report (HTML)`** 按鈕，一鍵產出比照 Google xTS 格式的獨立 HTML 報表（同步存至 `Downloads` 與 ADB 拉取路徑），並支援現場彈窗預覽。
* **變更：** 全面移除工程測項編號（`TC-*`），改用一般使用者皆可看懂的白話測試名稱。

---

### v1.0.2 (`versionCode: 3`)
**English**
* **Added:** Custom high-resolution **HP × Android 17** launcher icon (`ic_launcher.png` and `ic_launcher_round.png`) integrating HP blue badge, Android Bugdroid, and A17 circuit motifs.
* **Added:** Persistent bottom-right `2026 copyright @HP` notice.
* **Added:** Interactive developer Easter Egg (5 taps on the top title or bottom-right copyright reveals developer **Steven Teng**).

**繁體中文**
* **新增：** 自動繪製並綁定高解析度 **HP × Android 17 專屬 App 圖標**（含標準與圓形圖標，融合 HP 藍標、Android 機器人與 A17 電路意象）。
* **新增：** 畫面右下角加入 **`2026 copyright @HP`** 版權宣告。
* **新增：** 加入開發者彩蛋，連點頂部標題或右下角版權 5 下即彈出 **開發者是 Steven Teng** 專屬視窗。

---

### v1.0.1 (`versionCode: 2`)
**English**
* **Fixed:** Resolved immediate launch crash (`ClassNotFoundException: com.tpm.a17validator.MainActivity`) caused by empty/missing `classes.dex` under AGP 8.5.2 and Android 17 minor-API SDK directory naming (`platforms;android-37.0`).
* **Changed:** Upgraded Colab build pipeline to **AGP 8.13.0 / Gradle 8.13** with `compileSdk` `minorApiLevel = 0`, mandatory `clean` builds, and automated post-build ZIP/DEX class verification.
* **Added:** Edge-to-edge layout inset protection (`setFitsSystemWindows(true)`) for Android 15–17 system bars.

**繁體中文**
* **修正：** 修復開啟閃退問題（`ClassNotFoundException: MainActivity`），解決先前因 AGP 8.5.2 與 Android 17 `platforms;android-37.0` 命名差異導致的空殼 APK（缺 `classes.dex`）異常。
* **變更：** Colab 編譯鏈升級至 **AGP 8.13.0 / Gradle 8.13** 並採用 `minorApiLevel = 0`，強制執行 `clean` 編譯並於打包後自動開箱驗明 `classes.dex` 與 Activity 類別。
* **新增：** 補上 `setFitsSystemWindows(true)` 系統列邊距保護，避免畫面被狀態列或導覽列遮擋。

---

### v1.0.0 (`versionCode: 1`)
**English**
* **Initial Release:** First standalone Android 17 (API 37) POS & Tablet validation APK built with pure Android SDK + Java (zero external dependencies).
* **Included Modules:** USB Raw HID scan, hotplug checkout cart anti-reset, LAN printer TCP socket check, HTTPS CT check, Cross-Profile `127.0.0.1:8888` loopback host/client, Bluetooth SPP RFCOMM check, Portrait-lock Large-Screen Lab, Picture-in-Picture (PiP), GDPR consent dialog, and ADB Intent bridge (`--es auto_mode`).

**繁體中文**
* **首次發布：** 推出純 Android SDK + Java 零外部依賴之獨立版 Android 17（API 37）POS 與平板驗證工具。
* **內建功能：** 涵蓋 USB Raw HID 掃描、熱插拔結帳防遺失、區網出單機連線、HTTPS 憑證檢查、跨工作資料夾 `127.0.0.1:8888` 環回測試、藍牙 SPP RFCOMM 測試、強制直向鎖定大螢幕檢查頁、子母畫面（PiP）、GDPR 同意視窗與 ADB 遠端連動介面（`--es auto_mode`）。

---

*2026 copyright @HP | Developed by Steven Teng (HP Commercial POS QA Engineering)*
