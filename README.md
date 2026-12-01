# Hiroki Funata — research website

船田宙軌の研究者個人サイト。日本語・英語対応、Quarto + GitHub Pages。

- 公開先アカウント: `mentascoala-web`
- リポジトリ名: `mentascoala-web.github.io`
- 公開予定URL: https://mentascoala-web.github.io/
- 連絡先: funatahiroki@gmail.com

## 初回公開

1. https://github.com/new を開く。Ownerを `mentascoala-web`、Repository nameを `mentascoala-web.github.io`、公開範囲をPublicとする。Add READMEを有効にしてCreate repositoryを押す。同名のリポジトリがすでにある場合は新規作成・上書きをせず、その内容を確認する。
2. Settings → Pages → Build and deployment → Sourceで「GitHub Actions」を選ぶ。
3. Code → Add file → Upload filesを開く。このフォルダ自体ではなく、中身をすべてアップロードする。`index.qmd`、`_quarto.yml`、`en`、`assets`、`.github`、`.gitignore`、`README.md`がリポジトリ直下に配置されるようにする。MacではCommand + Shift + .で隠しファイルを表示できる。ZIPそのものはアップロードしない。
4. mainブランチにCommit changesする。
5. Actions → Build and publish Quarto websiteを開いて成功を確認する。必要ならRun workflowからmainを指定して実行する。
6. 公開URLで日本語・英語・画像・メールリンクを確認する。

`.github/workflows/publish.yml`がアップロードできなかった場合は、Add file → Create new fileでそのパスを入力し、ローカルの同ファイルの内容を貼り付けて保存する。

Publicではサイトだけでなくソースも公開される。掲載連絡先はGmailに統一済み。大学メールは含めていない。

## 更新

日本語は `index.qmd`、英語は `en/index.qmd` を編集する。翻訳は自動ではない。mainへの変更保存でサイトは自動更新される。

外観は `assets/styles.css`、模式図は `assets/w-c60.svg`、公開設定は `_quarto.yml` と `.github/workflows/publish.yml` にある。

ローカルで確認する場合はQuarto 1.11.9以降を用意して `quarto preview` を実行する。`quarto render` で `_site/` にHTMLが生成される。`_site/`、`.quarto/` はアップロード不要。

## 掲載情報

氏名、近畿大学大学院、DFT/DFTB、W–C₆₀・電場・電子状態は依頼内容に基づく。博士課程の開始時期、取得学位、所属期間、論文・受賞歴は未確認のため掲載していない。身分は大学院生 / Graduate Studentと表記。

図はフラーレンの60頂点・90辺を用いた模式図で、実際の吸着構造や電子状態の計算結果ではない。

## 公式資料

- https://quarto.org/docs/publishing/github-pages.html
- https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

このファイルと公開設定を準備した段階では、GitHub上の作成・公開は未実施。
