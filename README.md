# 📰 ダラス友愛学園だより（Web 版・公開用）

ダラス補習授業校の「学園だより」をスマートフォンで読みやすく表示する Web 版です。最新 6 号を公開し、本文検索もできます。

## アクセス方法

- URL: **https://jsdallas-koho.github.io/gakuen-dayori/**
- **@jsdallas.org の Google アカウントでのサインインが必要**です（サインイン後にブラウザ内で復号して表示）。ログイン情報は 55 分間ブラウザに記憶されます。本サイトは関係者専用です。URL を部外者に共有しないでください。

## このリポジトリについて

- これは **GitHub Pages で公開するための repo** で、完成したファイルだけが入っています。
- 作り方・更新手順・引継ぎ情報は、private repo **[gakuen-dayori-build](https://github.com/jsdallas-koho/gakuen-dayori-build)** の README を見てください（jsdallas-koho アカウントでのログインが必要）。
- 更新方法: **自動更新**：gakuen-dayori-build に新しい号の PDF を追加すると、GitHub Actions が変換してこの repo に反映します（この README.md は上書きされずに残ります）。
- ⚠️ **この repo のファイルを直接編集しないでください。** 変更は必ず gakuen-dayori-build 側で行います。

## ファイル

`index.html`（ポータル）、`newsletter_html/`（各号）、`assets/index.enc.json`（暗号化した検索索引）、`issues.json`（号の一覧）、`robots.txt`

## ご注意

- 掲載された内容（写真・氏名・連絡先等）は、ダラス補習授業校が広報の目的で作成したものです。著作権は同校に帰属します。再配布・再掲載は控えてください。
- うまくサインインできない場合は `info@jsdallas.org` までご連絡ください。

---
運営: ダラス補習授業校（Japanese School of Dallas）広報委員会
