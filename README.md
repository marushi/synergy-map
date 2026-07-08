# シナジーマップ

静的サイトです。ビルド不要、`index.html` を開くだけで動きます。`about.html` は「シナジーマップとは」の説明ページです(サイドバー下部のリンクから遷移します)。ホスティングする際は両方のファイルを同じフォルダに置いてください。

## ローカルで確認

`index.html` をダブルクリックしてブラウザで開くだけで動作します。

## 公開する方法(どれか一つ)

### GitHub Pages
```
git init
git add index.html README.md
git commit -m "pulse: project synergy map"
git branch -M main
git remote add origin <あなたのリポジトリURL>
git push -u origin main
```
リポジトリの Settings → Pages で `main` ブランチを指定すれば公開されます。

### Netlify (ドラッグ&ドロップ)
https://app.netlify.com/drop にこのフォルダをそのままドラッグするだけで即公開されます。

### Firebase Hosting(普段お使いのスタックに合わせるなら)
```
npm install -g firebase-tools
firebase login
firebase init hosting   # public ディレクトリにこのフォルダを指定
firebase deploy
```

## データについて

- 各プロジェクトの数値は `localStorage` にブラウザ単位で保存されます。
- 端末をまたいだ共有はしません(次のステップとして Firebase Firestore 化すれば複数端末で同期できます)。
- 「リセット」ボタンで保存データを消して初期値に戻せます。

## ノード構成を変える場合

`index.html` 内の `defaultData` と `edges` を書き換えるだけで、プロジェクトの追加・削除・関係線の変更ができます。
