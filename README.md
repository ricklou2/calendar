# RickLou Calendar

A streamlined, deeply customized build of the open-source [Fossify Calendar](https://github.com/FossifyOrg/Calendar), with the donation and tamper-detection popups removed and a simplified About page. Package `com.ricklou.calendar`; the single APK bundles arm64-v8a, armeabi-v7a and x86_64 and targets Android 16 (API 36).

---

## English

### Highlights

- Built-in daily Chinese lunar calendar and holiday pack for 1900–2100 (about 73,000 entries, including leap months and festival names).
- Chinese public holidays are enabled by default; the month view shows week numbers and grid lines by default.
- Switching the event time zone is allowed.
- Fixed a Joda-Time crash when parsing historical dates around daylight-saving changes (all-day events are now parsed in UTC).

### Differences from the official build

- Package name `com.ricklou.calendar` (official `org.fossify.calendar`), so it can be installed alongside the original.
- Signature/anti-tamper detection and the random fake-version dialog are disabled.
- Donation and ThankYou purchase popups are removed; the About page keeps only Privacy Policy, Third-party licenses and the version.
- The code `namespace` stays `org.fossify.calendar`; only the `applicationId` changes, so in-APK class paths remain `org.fossify.calendar.*`.
- A locally patched [Fossify Commons](source/fossify-commons) is wired in through `includeBuild`, replacing the Maven `org.fossify:commons` dependency.

### Download (v1.12.0 / versionCode 23)

The pre-built APK is in the [`bins/`](bins) folder.

| File | Size | MD5 |
|---|---|---|
| `Calendar.apk` | ~9.1 MB | `40283a41c4133cde4e0a16bfa0b180b5` |

### Build from source

Requirements: JDK 17, Android SDK Platform 36 with build-tools 36.0.0. The Gradle wrapper downloads Gradle and AGP automatically.

```bash
cd source/Calendar
export JAVA_HOME=/path/to/jdk-17
export ANDROID_HOME=/path/to/android-sdk
./gradlew :app:assembleFossRelease --no-daemon --console=plain
```

No keystore is shipped in this repository. To sign a release, set the following environment variables; otherwise the build is produced unsigned:

```bash
export SIGNING_STORE_FILE=/path/to/your.keystore
export SIGNING_STORE_PASSWORD=your_store_password
export SIGNING_KEY_ALIAS=your_key_alias
export SIGNING_KEY_PASSWORD=your_key_password
```

### Repository layout

```
calendar/
├── README.md          # This document
├── LICENSE            # GNU GPL v3.0
├── bins/              # Pre-built APK
└── source/
    ├── Calendar/      # Application module
    └── fossify-commons/  # Patched shared library
```

---

## 简体中文

### 亮点

- 内置 1900–2100 年每日农历与节假日包（约 7.3 万条，含闰月与节日名）。
- 默认启用中国法定节假日；月视图默认显示周数与网格线。
- 允许切换活动时区。
- 修复 Joda-Time 在夏令时附近解析历史日期的崩溃（全天事件改用 UTC 解析）。

### 与官方版差异

- 包名 `com.ricklou.calendar`（官方 `org.fossify.calendar`），可与原版共存安装。
- 关闭签名/反修改检测与随机假版本对话框。
- 移除捐赠与 ThankYou 购买弹窗；关于页仅保留隐私政策、第三方许可与版本。
- 代码 `namespace` 保持 `org.fossify.calendar`，仅改 `applicationId`，包内类路径仍为 `org.fossify.calendar.*`。
- 通过 `includeBuild` 接入本地修改版 [Fossify Commons](source/fossify-commons)，替换 Maven 的 `org.fossify:commons` 依赖。

### 下载（v1.12.0 / versionCode 23）

预编译 APK 位于 [`bins/`](bins) 目录。

| 文件 | 大小 | MD5 |
|---|---|---|
| `Calendar.apk` | 约 9.1 MB | `40283a41c4133cde4e0a16bfa0b180b5` |

### 从源码构建

环境要求：JDK 17、Android SDK Platform 36 与 build-tools 36.0.0，Gradle 与 AGP 由 wrapper 自动下载。

```bash
cd source/Calendar
export JAVA_HOME=/你的/jdk-17/路径
export ANDROID_HOME=/你的/android-sdk/路径
./gradlew :app:assembleFossRelease --no-daemon --console=plain
```

本仓库不包含任何签名密钥。如需签名发布，请设置以下环境变量，否则构建出未签名包：

```bash
export SIGNING_STORE_FILE=/你的/keystore/路径
export SIGNING_STORE_PASSWORD=你的仓库密码
export SIGNING_KEY_ALIAS=你的密钥别名
export SIGNING_KEY_PASSWORD=你的密钥密码
```

### 目录结构

```
calendar/
├── README.md          # 本文档
├── LICENSE            # GNU GPL v3.0
├── bins/              # 预编译 APK
└── source/
    ├── Calendar/      # 应用模块
    └── fossify-commons/  # 修改版共享库
```

---

## 繁體中文

### 亮點

- 內建 1900–2100 年每日農曆與節慶包（約 7.3 萬條，含閏月與節日名）。
- 預設啟用中國法定節慶；月檢視預設顯示週數與網格線。
- 允許切換活動時區。
- 修復 Joda-Time 在日光節約時間附近解析歷史日期的崩潰（全天事件改用 UTC 解析）。

### 與官方版差異

- 包名 `com.ricklou.calendar`（官方 `org.fossify.calendar`），可與原版共存安裝。
- 關閉簽章/反修改偵測與隨機假版本對話框。
- 移除捐贈與 ThankYou 購買彈窗；關於頁僅保留隱私權政策、第三方授權與版本。
- 程式碼 `namespace` 保持 `org.fossify.calendar`，僅改 `applicationId`，包內類別路徑仍為 `org.fossify.calendar.*`。
- 透過 `includeBuild` 接駁本地修改版 [Fossify Commons](source/fossify-commons)，取代 Maven 的 `org.fossify:commons` 依賴。

### 下載（v1.12.0 / versionCode 23）

預編譯 APK 位於 [`bins/`](bins) 目錄。

| 檔案 | 大小 | MD5 |
|---|---|---|
| `Calendar.apk` | 約 9.1 MB | `40283a41c4133cde4e0a16bfa0b180b5` |

### 從原始碼建置

環境需求：JDK 17、Android SDK Platform 36 與 build-tools 36.0.0，Gradle 與 AGP 由 wrapper 自動下載。

```bash
cd source/Calendar
export JAVA_HOME=/你的/jdk-17/路徑
export ANDROID_HOME=/你的/android-sdk/路徑
./gradlew :app:assembleFossRelease --no-daemon --console=plain
```

本倉庫不包含任何簽章金鑰。如需簽章發布，請設定以下環境變數，否則建置出未簽名包：

```bash
export SIGNING_STORE_FILE=/你的/keystore/路徑
export SIGNING_STORE_PASSWORD=你的倉庫密碼
export SIGNING_KEY_ALIAS=你的金鑰別名
export SIGNING_KEY_PASSWORD=你的金鑰密碼
```

### 目錄結構

```
calendar/
├── README.md          # 本文件
├── LICENSE            # GNU GPL v3.0
├── bins/              # 預編譯 APK
└── source/
    ├── Calendar/      # 應用模組
    └── fossify-commons/  # 修改版共享函式庫
```

---

## License

Licensed under the GNU General Public License v3.0, based on [Fossify Calendar](https://github.com/FossifyOrg/Calendar). See the [LICENSE](LICENSE) file for the full text.

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
