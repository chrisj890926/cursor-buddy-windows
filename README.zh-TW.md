<div align="center">

# Cursor Buddy 游標小夥伴

**讓可愛的角色跟著你的滑鼠跑。Mac 版免費下載，Windows 版測試中。**

[English](README.md) ・ 繁體中文

[**下載 Mac 版**](https://jesuschris.pages.dev/cursor-buddy/) ・ [**下載 Windows 測試版**](https://github.com/chrisj890926/cursor-buddy/releases) ・ [在瀏覽器試玩](https://jesuschris.pages.dev/cursor-buddy/)

<img src="docs/images/mochi-illustration.gif" width="480" alt="動畫示意：Mochi 貓咪跟著游標跑，按左鍵冒愛心，按右鍵冒藍色圓圈和星星，拖曳留下星星軌跡，最後 Mochi 自己變成游標">

<sub>動畫示意，Mochi 和特效畫得比實際大。</sub>

<img src="docs/images/demo.gif" width="800" alt="Mochi 貓咪跟著游標跑：點擊冒愛心、按右鍵冒圓圈和星星、拖曳留下星星軌跡">

<sub>畫面錄自官網的試玩區。</sub>

</div>

## 可以做什麼

- **跟著游標跑**：角色跟在游標旁邊，也可以直接變成游標。
- **點擊有反應**：左鍵冒愛心、右鍵冒星星、拖曳留下星星軌跡。
- **15 隻原創角色**：每隻都有一般版和游標版。
- **放自己的圖片**：加入去背的 PNG，就會出現在選單裡。
- **大小可調**：50% 到 200%。
- **中文和英文介面**：跟著電腦的語言，也可以自己選。
- **不收集資料**：不讀取你的檔案，唯一的連線是檢查有沒有新版本。

<img src="docs/images/characters.png" width="800" alt="15 隻內建角色，以及游標版的 Mochi">

<details>
<summary>看 Mac 和 Windows 的選單</summary>

<img src="docs/images/menus-zh.png" width="800" alt="Cursor Buddy 在 Mac 和 Windows 上的選單與角色清單">

Mac 選單是 1.0.5 完成前拍的，1.0.5 另外多了「這版更新了什麼」。

</details>

## 在 Mac 安裝

需要 macOS 14 以上，Apple 晶片和 Intel 都可以。

App 只有臨時簽章，**還沒有經過 Apple 公證**（Apple 的安全檢查），所以第一次打開會被 macOS 擋下。照下面做一次就好：

1. 到[官網](https://jesuschris.pages.dev/cursor-buddy/)或 [Releases](https://github.com/chrisj890926/cursor-buddy/releases) 下載 `.dmg`，打開後把 Cursor Buddy 拖到**應用程式**（Applications）。
2. 到「應用程式」雙擊 Cursor Buddy，看到「未打開」的視窗，按**完成**。
3. 打開**系統設定 → 隱私權與安全性**，往下捲到**安全性**，按**仍要打開**。
4. 再按一次**仍要打開**，輸入 Mac 的登入密碼或用 Touch ID。

完成後，角色圖示會出現在螢幕上方的選單列。[看圖解](https://jesuschris.pages.dev/cursor-buddy/#install)

## 在 Windows 安裝（測試版）

需要 Windows 10 或 11。

1. 到 [Releases](https://github.com/chrisj890926/cursor-buddy/releases) 下載 zip。大多數電腦選 **x64**，Snapdragon 等 ARM 筆電選 **arm64**。
2. 在 zip 上按右鍵，選**解壓縮全部**，再雙擊 `CursorBuddy.exe`。
3. 如果出現「Windows 已保護您的電腦」，按**其他資訊**，再按**仍要執行**。會出現這個畫面，是因為沒有購買程式簽章。

完成後，角色圖示會出現在右下角的時鐘旁邊。沒看到的話，先按 **^**。[看圖解](https://jesuschris.pages.dev/cursor-buddy/windows/#install)

## 更新

App 每次啟動會檢查新版本，有新版就會告訴你。先結束 Cursor Buddy，再換成新版：

- **Mac**：下載新的 `.dmg`，再把 App 拖到「應用程式」一次。
- **Windows**：下載新的 zip，用新的 `CursorBuddy.exe` 換掉舊的。

**你自己加的圖片會保留**，設定、改過的內建角色、刪掉的角色，也都會維持原樣。這些資料放在另外的資料夾，更新不會蓋掉：

- Mac：`~/Library/Application Support/CursorBuddy`
- Windows：`%APPDATA%\CursorBuddy`

兩個系統都實際從 1.0.4 升級到 1.0.5，並逐一比對過每個檔案。

## 已知限制

- **Windows 是測試版**：x64 版通過了雲端 Windows 電腦的自動測試，還沒有在實體電腦上試過。arm64 版只確認能建置，沒有實際執行過。
- **雙螢幕和開機自動啟動**：Windows 版還沒有大量實測。
- **Windows 的游標版角色會和原本的箭頭一起出現**：只想看到角色，就在選單取消勾選「顯示系統游標」。
- **兩個版本都沒有付費的開發者簽章**：所以第一次打開時，系統會跳出警告。

遇到問題，歡迎到 [Instagram](https://www.instagram.com/jesuschris.studio/) 告訴我。

## 確認下載的檔案

每個版本都附 `SHA256SUMS.txt`。執行下面其中一行，比對結果是否相同：

```
# Mac
shasum -a 256 CursorBuddy-1.0.5.dmg

# Windows
certutil -hashfile CursorBuddy-Windows-x64-1.0.5.zip SHA256
```

## 關於這個專案

Cursor Buddy 是 Jesus Chris 的個人作品，在多個 AI coding agent（會寫程式的 AI 助手）協助下開發。Mac 版用 Swift 寫成，Windows 版用 C# 和 .NET 8。

這裡只放安裝檔和說明，不公開原始碼。

[官網](https://jesuschris.pages.dev/cursor-buddy/) ・ [更新說明](https://jesuschris.pages.dev/updates/) ・ [放自己的圖片](https://jesuschris.pages.dev/cursor-buddy/custom/) ・ [隱私權說明](https://jesuschris.pages.dev/privacy)
