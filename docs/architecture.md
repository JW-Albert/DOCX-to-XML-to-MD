# 架構說明

這份文件給要修改轉換器的開發者，說明資料從哪裡讀取、如何轉成 Markdown。程式都在 `src/main.py`。

## 讀取檔案

`.docx` 與 `.pptx` 本身就是 zip。程式用 `zipfile` 直接開啟，不需要改副檔名或先解壓縮。

| 需要的資訊 | DOCX 位置 | PPTX 位置 |
|---|---|---|
| 內文與結構 | `word/document.xml` | `ppt/slides/slideN.xml` |
| 圖片檔 | `word/media/*` | `ppt/media/*` |
| 圖片與位置的對應 | `word/_rels/document.xml.rels` | `ppt/slides/_rels/slideN.xml.rels` |
| 標題 | `word/styles.xml` | `type="title"` 或 `ctrTitle` 的 placeholder |
| 清單種類 | `word/numbering.xml` | `a:pPr` 的 `lvl`、`a:buChar`、`a:buAutoNum` |
| 投影片順序 | 不適用 | `ppt/presentation.xml` 的 `sldIdLst` |

內文以 `rId` 引用圖片，`.rels` 檔再把 `rId` 對應到 zip 內的路徑。程式讀到圖片標記時，就在該處輸出 `![imageN.png](<主檔名>_media/imageN.png)`，並把圖片寫入 `_media/`。

## 主要元件

| 名稱 | 責任 |
|---|---|
| `Package` | 讀取 zip、解析 `.rels`、匯出圖片，兩種格式共用 |
| `Docx` | 轉換段落、標題、清單、表格、圖片與文字方塊 |
| `pptx()` | 依投影片順序轉換標題、內文、圖片與表格 |
| `fmt()`、`table()`、`join()` | 產生粗斜體、表格與段落間距 |
| `convert()`、`main()` | 轉換單一檔案、處理命令列參數與錯誤 |

## DOCX 規則

- 相鄰且格式相同的文字會合併，避免輸出多餘的 `*`。
- 標題先看樣式名稱 `Title` 與 `Heading N`；名稱被在地化時，改看 `outlineLvl`。
- 清單可以由段落或樣式指定，但不會追蹤樣式的 `basedOn`。
- 會讀取修訂中插入的文字（`w:ins`）與內容控制項（`w:sdt`），略過已刪除的文字（`w:del`）。
- 圖片支援 `w:drawing` 與舊版 `w:pict`，並略過 `mc:Fallback`，避免重複輸出。
- 橫向合併的儲存格以空欄補齊；`|` 會跳脫。

## PPTX 規則

- 每張投影片輸出成 `## 標題`，沒有標題時使用 `## Slide N`。
- 內文 placeholder 輸出成清單，一般文字方塊輸出成段落。
- 圖形依 XML 中的順序輸出。

## 錯誤處理

副檔名不支援、zip 損壞、XML 無法解析或缺少必要檔案時，`main()` 會在 stderr 顯示錯誤，繼續處理下一個檔案，最後以結束碼 1 結束。
