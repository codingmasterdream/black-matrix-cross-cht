# 正邪幻想史 BLACK/MATRIX CROSS 繁體中文化補丁

PlayStation《ブラックマトリクス クロス》（SLPS-02962、SLPS-02963）的非官方繁體中文化補丁。

**[前往 Releases 下載](../../releases)**

> **禁止轉載、禁止販售。** 本補丁完全免費，只在此處發布。若你是付費取得，請向賣家退款。想分享給朋友，請給對方本頁網址。

## 注意事項

- 本專案只提供補丁，**不含遊戲**。你必須自備日文原版的光碟備份，請勿在 Issues 索取或提供遊戲檔案。
- 目前版本為 v0.9。文字已全部翻譯，但**尚未完整通關測試**，請保留多個存檔。
- 譯文在 AI 協助下完成，尚未全部經人工審定，歡迎回報錯誤。

## 中文化內容

- 對話、選單、道具與介面文字
- 標題卡：章節、戰鬥、時間、小遊戲說明、結局
- 影片：片頭字幕，以及有語音影片的字幕

### 已知限制

- 標題卡文字為重新繪製，質感與原廠手工字體不同。
- 影片經重新壓縮，畫質可能略降。
- 語音字幕依 AI 聽寫的日文翻譯，未經人工核對，可能有誤。
- 影片的工作人員名單維持日文。

## 套用方法（Windows）

兩張光碟都要套用。

1. 核對原版映像檔。在檔案所在的資料夾開啟 PowerShell，執行：

   ```powershell
   Get-FileHash "Black-Matrix + (Japan) (Disc 1).bin" -Algorithm SHA1
   Get-FileHash "Black-Matrix + (Japan) (Disc 2).bin" -Algorithm SHA1
   ```

   | 光碟 | 位元組 | SHA-1 |
   |---|---|---|
   | 1 | 511863408 | `aae3c19ff5c68a686d1f76c2360e43d4f20ffd88` |
   | 2 | 686497056 | `d6a6b3f7eb39f7e36ab5361fae3e3402351c636e` |

   不相符就無法套用。檔名可以不同，指令中改成你的檔名即可。

2. 下載 [xdelta3 3.1.0](https://github.com/jmacd/xdelta-gpl/releases/tag/v3.1.0) 的 Windows 版，解壓縮後把執行檔改名為 `xdelta3.exe`。
3. 將 `xdelta3.exe`、補丁解壓縮後的檔案、兩個原版 `.bin` 放在同一個資料夾。
4. 在該資料夾開啟 PowerShell，執行：

   ```powershell
   .\xdelta3.exe -d -B 1073741824 -s "Black-Matrix + (Japan) (Disc 1).bin" "Disc1.xdelta" "disc1_cht.bin"
   .\xdelta3.exe -d -B 1073741824 -s "Black-Matrix + (Japan) (Disc 2).bin" "Disc2.xdelta" "disc2_cht.bin"
   ```

5. 用模擬器開啟 `disc1_cht.cue`。`.cue` 要與同名的 `.bin` 放在一起。

套用後的 SHA-1 寫在壓縮檔內的 `README.txt`，可用來確認結果。`-B 1073741824` 不可省略。

## 回報問題

請在 Issues 寫明：補丁版本、使用的模擬器或主機、章節與場景，並附上截圖。後期劇情請在標題註明「劇透」。

## 使用條款與版權

- 本補丁是非官方、非營利的愛好者作品，與原權利人無關，也未獲其授權。遊戲的一切權利屬原權利人。
- 未經同意，禁止轉載、販售、營利使用、修改後再發布，也禁止散布已套用補丁的映像檔。完整內容見 [使用條款](LICENSE.md)。
- 本專案**不是開源專案**。字型與第三方工具的授權見 [第三方元件](THIRD_PARTY.md)。
- 權利人若有疑慮，請透過 Issues 聯絡，將配合下架。
