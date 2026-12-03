# DuoReader

縦書きの日本語PDFを見開きで読むためのWebアプリ（PWA）。

- 使い方: iPhoneのSafariで公開URLを開き、共有ボタン →「ホーム画面に追加」。
- 取り込んだPDF・マーカー・書き込みは端末内（IndexedDB）にだけ保存され、このリポジトリやサーバーには送られません。
- PDF表示に [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174（Apache-2.0）を同梱しています。
