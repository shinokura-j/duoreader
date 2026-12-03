# DuoReader

縦書きの日本語PDFを見開きで読むためのWebアプリ（PWA）。

- 使い方: iPhoneのSafariで公開URLを開き、共有ボタン →「ホーム画面に追加」。
- 取り込んだPDF・マーカー・書き込みは端末内（IndexedDB）にだけ保存され、このリポジトリやサーバーには送られません。
- PDF表示に [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174（Apache-2.0）を同梱しています。

## 社務アプリのランチャー（apps/）

`apps/` には、Google Apps Script などで作った社務アプリをiPhoneのホーム画面にアイコン付きで置くための小さな入口ページがあります。各ページは開くとすぐ本来のアプリのURLへ移動するだけで、データは持ちません。一覧: https://shinokura-j.github.io/duoreader/apps/
