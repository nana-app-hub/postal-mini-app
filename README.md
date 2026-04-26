# GitHub Pages Starter

GitHub Pages ですぐ公開できる、HTML 単体サンプル集です。

## 使い方（ローカル）

1. `index.html` をブラウザで開く（ToDo サンプル）
2. `postal-mini.html` をブラウザで開く（郵便確認ミニ版）
3. どちらも localStorage で状態が保存されます

## ファイル構成

- `index.html`: ToDo サンプル
- `postal-mini.html`: 郵便確認ミニ版（届いた/支払い完了/履歴）

## 公開手順（GitHub）

1. GitHub で新しいリポジトリを作成する
2. この `github-pages-starter` フォルダ内のファイルをアップロードする
3. `Settings` -> `Pages` を開く
4. `Deploy from a branch` を選び、`main` / `/root` を指定して保存
5. 数分後に表示される URL にアクセスする

### 公開後のアクセス例

- `https://<ユーザー名>.github.io/<リポジトリ名>/` -> `index.html`
- `https://<ユーザー名>.github.io/<リポジトリ名>/postal-mini.html` -> 郵便確認ミニ版

## 用語のかんたん説明

- GitHub Pages: GitHub 上の HTML をそのまま Web 公開する機能
- localStorage: ブラウザの中にデータを保存する仕組み
- Deploy: 公開環境へ反映すること
