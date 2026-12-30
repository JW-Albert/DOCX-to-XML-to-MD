# DOCX-to-XML-to-MD

給需要把 Word（`.docx`）與 PowerPoint（`.pptx`）轉成 Markdown 的人：一個指令輸出 `.md`，圖片存成獨立檔案，並放在原文對應的位置。只使用 Python 標準函式庫。

[![PyTest](https://github.com/JW-Albert/DOCX-to-XML-to-MD/actions/workflows/pytest.yaml/badge.svg)](https://github.com/JW-Albert/DOCX-to-XML-to-MD/actions/workflows/pytest.yaml)

## 快速開始

需要 Python 3.10 以上，不必安裝其他套件。

```bash
git clone https://github.com/JW-Albert/DOCX-to-XML-to-MD.git
cd DOCX-to-XML-to-MD
python3 src/main.py tests/fixtures/report.docx tests/fixtures/deck.pptx -o output/
```

會產生 `output/report.md`、`output/deck.md`，圖片在 `output/report_media/` 與 `output/deck_media/`。`report.md` 的內容如下：

```markdown
# Sample

plain **bold** *italic*

- bullet
1. step one
2. step two

![image1.png](report_media/image1.png)

| H1 | H2 |
| --- | --- |
| v1 | v2 |

## Section

end
```

不加 `-o` 時，結果會放在原始檔旁邊。**同名的 `.md` 與圖片會直接覆寫。**

一次可以轉換多個檔案。其中一個失敗時，錯誤會顯示在 stderr，其他檔案繼續轉換，結束碼為 1。

## 支援內容

| 內容 | `.docx` | `.pptx` |
|---|---|---|
| 標題 | 標題樣式，最多 6 層 | 每張投影片一個 `##` 標題 |
| 粗體、斜體 | 支援 | 支援 |
| 清單 | 項目符號、編號、巢狀 | 巢狀，一律輸出為項目符號 |
| 表格 | 支援 | 支援 |
| 圖片 | 支援 | 支援 |
| 超連結 | 支援 | 不支援 |
| 文字方塊 | 支援 | 支援 |

## 運作方式

```mermaid
flowchart LR
    A[".docx / .pptx（zip）"] --> B["讀取 XML"]
    A --> C["讀取 .rels 圖片對應"]
    B --> D["依 XML 順序產生 Markdown"]
    C --> D
    D --> E[".md"]
    D --> F["_media/ 圖片"]
```

各部分對應的 XML 位置見[架構說明](docs/architecture.md)。

## 關鍵設計決策

- **清單依視覺縮排決定層級。** 手動修改過的 Word 文件，同一層清單常混用不同的內部層級編號。程式改看縮排距離。代價是縮排本身混亂時，層級也會錯。
- **編號輸出實際數字。** 清單中間插入其他內容時，Markdown 可能重新從 1 編號，所以程式自己計數。代價是無法接續另一個清單定義的編號。
- **表格第一列固定當標題列。** Markdown 表格必須有標題列。代價是沒有標題的表格，第一列資料也會變成標題。

## 限制

- 找不到的圖片與外部連結圖片會略過，**不會顯示警告**。
- 不轉換頁首、頁尾、註腳、批註與講者備忘稿。
- `.pptx` 依檔案中的順序輸出，不依畫面位置，版面複雜時順序可能不同。
- 文字中的 Markdown 特殊字元不會跳脫。
- 同一批中的 `a.docx` 與 `a.pptx` 都會輸出到 `a.md`，後者覆寫前者。
- EMF 與 WMF 圖片會原樣輸出，多數瀏覽器無法顯示。
- 不支援舊格式 `.doc` 與 `.ppt`。

測試使用程式產生的檔案，CI 環境為 `ubuntu-latest`、Python 3.10。由 Microsoft Office 製作的實際文件尚未驗證。

## 開發

```bash
bash python/Linux_venv.sh
bash PyTest/Linux.sh
```

Windows 可改用 `python\Windows.bat` 與 `PyTest\Windows.bat`，需要 [uv](https://docs.astral.sh/uv/getting-started/installation/)；Windows 腳本尚未驗證。

## 授權

[MIT](LICENSE)
