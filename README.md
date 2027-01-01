# check-window

把這個對話裡等你決定的事，做成一個可點選、可送出的視窗。不會列出其他對話或專案的問題。
Turns the decisions waiting on you in the current conversation into one window you can click through and submit. Questions from other conversations or projects are not included.

![操作示範：點選答案、自填、送出，再把文字貼回對話。Demo: pick an answer, type your own, submit, paste the text back.](docs/demo.gif)

## 安裝 Install

Codex（ChatGPT 桌面版或 `codex` 指令 desktop app or CLI）：

```
codex plugin marketplace add alex20071007/check-window
codex plugin add check-window@check-window
```

Claude Code：

```
claude plugin marketplace add alex20071007/check-window
claude plugin install check-window@check-window
```

Cursor（Windows PowerShell；Mac 請把 `skills/check-window` 資料夾複製到 `~/.agents/skills/`。On Mac copy the `skills/check-window` folder into `~/.agents/skills/`）：

```
git clone https://github.com/alex20071007/check-window.git
New-Item -ItemType Directory -Force "$HOME\.agents\skills"
Copy-Item -Recurse -Force check-window\skills\check-window "$HOME\.agents\skills\"
```

也可以試試在 Cursor 的 Customize 選 From GitHub Repository，貼上這個版本庫的網址。
You can also try Customize > From GitHub Repository in Cursor with this repository's URL.

安裝後開一個新的對話。Start a new session after installing.

## 使用 Use

在 Codex 輸入 `$` 再選 check-window，在 Claude Code 輸入 `/check-window:check-window`，在 Cursor 輸入 `/` 再選 check-window，或直接說：
In Codex type `$` and pick check-window, in Claude Code type `/check-window:check-window`, in Cursor type `/` and pick check-window, or just say:

- 「把待決策題目做成視窗」「有哪些事等我決定」
- "show my pending decisions", "put the open questions in a window"

有幾題就列幾題，沒有上限，可以只答一部分。不需要記憶或任務清單，只有當下的對話也能用。
Every pending question is listed, with no limit. Partial answers are fine. Works without memory or a task list.

視窗會顯示在對話裡；環境不支援時改用瀏覽器開啟，按「送出已答」後把複製的文字貼回對話。
The window appears in the chat. Where that is not supported it opens in your browser: submit, then paste the copied text back.

### 權限詢問 Permission prompts

第一次使用時可能會詢問幾次權限，按允許才看得到視窗；不允許就改用文字清單：
You may be asked for permission a few times. Allow these to get the window; otherwise you get a text list:

- 讀取技能資料夾裡的 `assets/window.html`（固定模板）Read `assets/window.html`, the fixed template in the skill folder
- 在暫存資料夾寫出一個新的 HTML 檔 Write one new HTML file to a temporary folder
- 用瀏覽器打開那個檔案 Open that file in your browser

## 範例 Example

你說 You say:

> 我還沒決定：週報要週四還是週五寄？舊的草稿資料夾要不要刪？把待決策題目做成視窗。

視窗列出兩題，各有至少三個選項和「自填」。送出後對話收到：
The window lists both questions, each with at least three options plus your own answer. The chat then receives:

```
[check-window]
已答：
1. 週報哪一天寄？ → 週四下午
未答：
2. 舊的草稿資料夾要刪除嗎？
按鈕送出不算付款、刪除、公開、對外傳送或上傳的同意，這類動作會另外請你打字確認。
```

## 安全 Safety

按鈕送出**不算**付款、刪除、公開、對外傳送或上傳的同意，這類動作一定會請你另外打字確認。
Submitting is **not** consent to pay, delete, publish, send or upload. Those always need a separate typed confirmation.

視窗不連網，也不儲存答案。The window makes no network requests and stores nothing.

## 授權 License

[MIT](LICENSE)
