# PdfDesk

PdfDesk 是 Windows x64 的本機 PDF 工具。合併多份 PDF、重排頁序，或點選 PDF 中的文字進行修改。文件全程在電腦上處理。

## 下載

到 [GitHub Releases](https://github.com/NickYCLin/PdfDesk/releases/latest) 下載 Windows x64 ZIP。將整個壓縮檔解壓縮後，開啟其中的 `PdfDesk.exe`。免安裝，請保留執行檔旁的 `_internal` 資料夾。

## 使用方式

- **合併 PDF**　加入兩份以上 PDF，選取頁面即可預覽。按住 Ctrl 可選取不連續頁面，按住 Shift 可選取連續頁面，再按「移除所選頁面」。可用上移、下移調整剩餘頁面的順序，最後按「合併並另存 PDF」。
- **編輯文字**　開啟 PDF，點選頁面上可反白的文字並輸入新內容。原字型缺字時，可選擇 Noto Sans TC。確認預覽後按「另存 PDF」。

目前支援部分有文字層的橫排 PDF，適合修改名稱、日期與短句。掃描頁、轉外框文字、直排或特殊版面可能無法改字。長文替換不會重排版面。合併以頁面為單位，文件層級的表單、目錄、簽章及附件不在支援範圍。

ZIP 包含第三方授權。第一版執行檔未簽署 Authenticode，Windows 可能顯示 SmartScreen 提示。可比對 Release 的 `SHA256SUMS.txt` 查驗檔案完整性。
