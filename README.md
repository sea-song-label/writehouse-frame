# writehouse-frame

Write House（SNS文案の承認画面）を**枠に入れて表示するだけ**のページ。

## なぜあるか

Write House は Google Apps Script で動いている。Apps Script のページを直接開くと、
Google が上部に青い帯（「このアプリケーションは Google Apps Script のユーザーによって
作成されたものです／不正行為を報告／詳細」）を差し込む。**この帯はアプリの中からは消せない**
——帯は外側の枠に属していて、内側からは手が届かないため。

**枠に入れて表示すると、その外側ごと隠れる。**それだけのページ。

2026-09-20、Rさん「毎回上にこれが出るのがうざいんだけどどうにかならない？」を受けて作成。

## 仕組み

- Apps Script 側に `setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` を入れてある
  （これが無いと、他のページから枠に入れることを Google が拒否する）
- このページは `<iframe>` を1つ置くだけ

## 合言葉の扱い

🔴 **このページに合言葉は書かない。**

- 初回だけ、画面の入力欄に貼り付ける。以後はその端末の `localStorage` に残る
- URL の `#k=合言葉` でも渡せる（`#` より後ろはサーバーに送られない）。受け取ったら URL から消す
- **合言葉が無い状態でこのページを開いても、Write House の中身は見えない**
  （Apps Script 側が合言葉を確認して、違えば何も返さない）

## 置き場所

GitHub Pages。**ファイルを直接開く方式（file://）では動かない**——
オリジンが `null` になり、Google 側の認証の流れが成立しないため。必ず配信された状態で開く。

## 注意

開くまで20秒ほどかかる。これは枠に入れたせいではなく、Write House 自体がもともと遅いため。

正本＝`Sea Song Vault/02_Projects/Sea Song Label/company/pr/notes/sns-editorial-system.md`
