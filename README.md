# メザマシフト サポートサイト

App Store の「サポートURL」「プライバシーポリシーURL」用の静的ページ。

- `index.html` … サポート（使い方・FAQ・お問い合わせ）
- `privacy.html` … プライバシーポリシー

## GitHub Pages で公開する手順

アプリ本体リポジトリ（`mezamashift`）は非公開のままにし、**この2ファイル専用の公開リポジトリ**を作って公開する。

1. GitHub で新規リポジトリを作成（例: `mezamashift-support`、**Public**）。
2. このフォルダを push する:
   ```bash
   cd "C:/Users/81805/Desktop/mezamashift-support"
   git init
   git add index.html privacy.html README.md
   git commit -m "サポート／プライバシーポリシーページを追加"
   git branch -M main
   git remote add origin https://github.com/96ossOcean/mezamashift-support.git
   git push -u origin main
   ```
3. リポジトリの **Settings › Pages** で、Source を **Deploy from a branch** → Branch: `main` / `/ (root)` に設定して保存。
4. 1〜2分待つと公開される。

## 公開後のURL（App Store Connect に入力）

- **サポートURL**: `https://96ossocean.github.io/mezamashift-support/`
- **プライバシーポリシーURL**: `https://96ossocean.github.io/mezamashift-support/privacy.html`

> 反映まで数分かかることがある。ブラウザで両URLが開けることを確認してから入力する。
