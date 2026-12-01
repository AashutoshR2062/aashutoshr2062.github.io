# Hiroki Funata — research website

Quarto + GitHub Pages / 日本語・英語

## 編集するファイル

| ページ | 日本語 | English |
|---|---|---|
| ホーム・プロフィール・連絡先 | index.qmd | en/index.qmd |
| 研究紹介 | research.qmd | en/research.qmd |
| 研究実績 | publications.qmd | en/publications.qmd |

研究実績ページの「掲載準備中です。」を、確認済みの論文・発表・受賞情報で置き換えてください。英語版は別途編集します。

- 色や文字サイズ: assets/styles.css
- 模式図: assets/w-c60.svg
- 公開先: _quarto.yml の website.site-url
- 自動公開: .github/workflows/publish.yml

## URL移行

この版は希望URL https://hiroki-funata.github.io/ に設定しています。
GitHubのユーザー名を hiroki-funata に変更した後、リポジトリ名を hiroki-funata.github.io に変更してから反映します。ユーザー名の利用可否はGitHubの変更画面で確認します。
旧アカウントのまま公開する場合は、_quarto.yml の site-url を https://mentascoala-web.github.io に戻します。
GitHub Pages の Source は GitHub Actions を使用します。

## ローカル確認

Quarto 1.11.9以降で quarto preview または quarto render を実行します。
_site/ と .quarto/ はアップロードしません。

所属・身分・連絡先の(at)表記はGitHub上の原稿を引き継いでいます。未確認の研究実績は追加していません。
