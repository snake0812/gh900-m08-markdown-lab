# GH-900 技術溝通手冊

> **提示**：Markdown 是輕量化標記語言，在純文字編輯狀態下仍保有極佳可讀性，並支援標準 HTML 向下相容。

## 專案簡介

本專案示範如何在 GitHub 使用 **粗體重點**、*斜體強調*、***粗斜體組合*** 與 ~~刪除線~~ 清楚表達技術脈絡。若要顯示原始符號，可使用反斜線脫逸，例如：\*這段文字不會變斜體\*。

### 核心溝通場景

1. 專案文件：`README.md`、`CONTRIBUTING.md`
2. 問題追蹤：Issues 回報與重現步驟
3. 程式碼審查：Pull Request 變更摘要與討論
   - 支援使用兩個或四個空白縮排建立巢狀清單
   - 減號 `-` 與星號 `*` 皆可作為無序清單符號

## 常用資源與指令速查

更多官方語法說明請參考 [GitHub Markdown 官方文件](https://docs.github.com/en/get-started/writing-on-github)。

![GitHub Octocat 示意圖](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

### Markdown 常用對照表

| 語法類別 | 撰寫方式 | 常見用途 |
| :--- | :---: | :--- |
| 超連結 | `[文字](網址)` | 指向文件、API 規格或相關專案 |
| 圖片嵌入 | `![替代文字](圖片網址)` | 貼上錯誤截圖、架構圖（Alt text 支援螢幕閱讀器） |
| 行內程式碼 | `git status` | 在段落中標示檔名、指令或變數名稱 |

```BASH
git clone https://github.com/<your-username>/gh900-m08-markdown-lab.git
git status
```

```JAVASCRIPT
const greeting = (name) => `Hello, ${name}!`;
console.log(greeting("GitHub Markdown"));
```

## 發布前檢查清單 (Task Lists)

- [x] 完成專案介紹與基礎語法排版
- [x] 補齊指令範例與對照表格
- [ ] 完成 Pull Request 審查與合併

## 協作流程圖 (Mermaid)
```MERMAID
flowchart LR
    A[建立功能分支] --> B[撰寫 Markdown 並預覽]
    B --> C[發起 Pull Request]
    C --> D{審查通過？}
    D -- 是 --> E[合併至 main]
    D -- 否 --> B
```    
