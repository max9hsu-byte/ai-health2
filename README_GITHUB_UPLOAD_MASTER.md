# GitHub 上傳版整理清單（完整修正版）

這份上傳包已整合：
1. Flutter 主專案（含本機加密、OCR、藍牙、匯出分享、基因資料模型）
2. Codemagic 自動重建 Android 專案 workflow
3. Figma 完整設計素材包 v3

---

## 一、上傳前你應該看到的根目錄內容

至少要有：

- `pubspec.yaml`
- `lib/`
- `codemagic.yaml`
- `CODEMAGIC_REGEN_ANDROID_GUIDE.md`
- `design/AI_Health_App_Figma_Full_Pack_v3/`

---

## 二、這份包已包含的功能

### App 功能
- 健康紀錄首頁 Dashboard
- AI 健康提醒
- AI 提醒詳情與查看分析
- 常規 / 進階 / 特定 / 癌症 / 基因檢測分類
- 基因功能、基因位點、基因型、潛在風險、基因點位說明
- 手動輸入頁（分類 / 子分類 / 項目下拉選單）
- OCR 拍照辨識
- 藍牙裝置掃描與選取
- 本機 AES 加密儲存
- 多語系（繁中 / 英文 / 日文 / 韓文）
- 基本報告匯出 PDF
- 匯出分享
- 完整分析報告
- 基因風險交叉分析
- 我的頁面與設定頁

### 設計資料
- Figma 素材包完整頁面
- v3 合併後設計資產
- 可作為 UI/UX 對照與補頁依據

### 雲端打包
- Codemagic debug APK workflow
- Codemagic release APK workflow
- Codemagic AAB workflow
- build 前自動重建官方支援的 Android 專案

---

## 三、上傳 GitHub 的正確方式

### 方法 A：GitHub 網頁直接上傳
1. 建立新的 GitHub repository
2. 名稱建議：`ai-health-app-master`
3. 點 `Upload files`
4. 把 **AI_Health_Upload_Master 資料夾內的所有內容** 拖進去
5. 確認 `codemagic.yaml` 在 repo 根目錄
6. Commit changes

### 你上傳後根目錄應長這樣
- `pubspec.yaml`
- `lib/`
- `codemagic.yaml`
- `README_GITHUB_UPLOAD_MASTER.md`
- `design/`

⚠️ 不要把最外層資料夾再包一層上傳。

---

## 四、接 Codemagic 的步驟

1. 登入 Codemagic
2. Add application
3. 選 GitHub repo：`ai-health-app-master`
4. Codemagic 會讀到 `codemagic.yaml`
5. 先跑：
   - `android-apk-debug`

---

## 五、如果你要正式上架

後續再補：
- Android keystore
- Play 商店隱私權政策
- App icon / 截圖 / Feature Graphic
- AAB release build

---

## 六、這次修正版特別注意

這份包的 Android build 不是直接依賴手工 android 結構，
而是由 Codemagic 先執行：

`flutter create . --platforms=android --org com.example`

因此更容易避開：
- unsupported Gradle project
- Android 結構不相容
- 缺少 wrapper / 原生骨架

---

## 七、建議測試順序

1. 先成功產出 debug APK
2. 安裝到 Android 手機
3. 測試：
   - 開啟 App
   - OCR
   - 藍牙掃描
   - 報表匯出
   - 分享
   - 基因報告頁
4. 再處理 release 與上架
