# 㗊品 TRIONE 技能包：把簡報、標準作業或一個點子，做成兩頁網站

[English](README.md) · **繁體中文**

給 Claude、ChatGPT、Gemini 用的免費技能包。把簡報、教材、標準作業，或只有一個點子交給 AI，它會做出兩個網頁：首頁和內容頁。課綱一直在最上面，不用往下捲。

[![㗊品 TRIONE 免費翻頁書](images/book-zh.jpg)](https://opsprooflab.github.io/trione/)

## 要下載哪一個？

| 技能 | 語言 | 下載 |
|---|---|---|
| [trione-two-page](skills/trione-two-page/SKILL.md) | 繁體中文 | [trione-two-page.zip](https://github.com/opsprooflab/trione-skills/raw/main/downloads/trione-two-page.zip) |
| [trione-two-page-en](skills/trione-two-page-en/SKILL.md) | 英文 | [trione-two-page-en.zip](https://github.com/opsprooflab/trione-skills/raw/main/downloads/trione-two-page-en.zip) |

## 怎麼裝

**Claude（網頁或 App，免費版也可以）**
1. 下載上面的 zip，不用解壓縮。
2. 打開設定（Settings）裡的 Capabilities，把「Code execution and file creation」開啟。
3. 到 Customize > Skills，按 +，選上傳技能（Upload a skill），選剛剛的 zip。

**ChatGPT、Gemini 或其他 AI**
1. 打開 [SKILL.md](skills/trione-two-page/SKILL.md)，全部複製。
2. 開一個新對話貼上，再貼下面那一句。

**Claude Code、Codex、Cursor 等寫程式的 AI**
```bash
npx skills add opsprooflab/trione-skills --skill trione-two-page
```

## 第一句話這樣說

> 照這份技能，把我的點子做成兩頁網站。我是新手，一次只問我一題，做完一步等我說好再繼續。我的點子是：＿＿＿

說「好」之後，AI 要一到四分鐘才做得完，畫面停在「思考中」是正常的。ChatGPT 會給你兩個檔下載；Gemini 會給兩段程式碼，照它說的檔名存在同一個資料夾就能打開。

## 你會拿到什麼
- 兩個網頁：`index.html` 和 `content.html`，用瀏覽器就能打開。
- 完整課綱固定在最上面，目前那一格會亮。
- 手機直拿、手機橫拿、電腦，都是一個畫面。
- 每一格都有自己的網址，例如 `content.html#p2-1`。
- 每一頁有一個小小的「用㗊品做的」連結。**不想要可以拿掉**：跟 AI 說一聲，或刪掉有 `class="by-trione"` 的那一行。

卡住了？[免費翻頁書](https://opsprooflab.github.io/trione/)每一步都有圖，技能也會告訴你該看哪一頁。想從自己的行業開始，可以到[㗊品官網](https://opsprooflab.github.io/trione-lab/)選。

## 隱私
這份技能只有文字，沒有程式，不收集任何資料，不需要帳號或金鑰。小標連結只有在別人點它的時候，才會打開我們的網站。

## 授權
技能包的文字採用 [CC BY 4.0（姓名標示）](LICENSE)：可以自由使用、修改、分享，工作上也可以用。把技能包或你改過的版本分享出去時，要保留下面的出處，並說明改了什麼：

> 改自「㗊品 TRIONE 技能包」，作者 [㗊品 TRIONE](https://opsprooflab.github.io/trione-lab/)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

你用它做出來的頁面是你自己的，上面的小連結可以留，也可以拿掉。

書的封面圖和「㗊品 TRIONE」這個名稱不在這份授權裡。
