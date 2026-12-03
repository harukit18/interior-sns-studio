# Interior SNS Studio ランディングページ

インテリア・生活雑貨ブランド専門の Instagram 投稿制作サービス「Interior SNS Studio」の紹介ページです。
HTML・CSS・JavaScript だけで作られていて、ビルドやインストールは不要です。

## フォルダの中身

```
interior-sns-studio/
├── index.html      ← ページ本体（文章・リンクはここを編集）
├── style.css       ← デザイン（色・余白など）
├── script.js       ← メニュー・FAQ・スクロールの動き
├── README.md       ← このファイル
└── assets/
    ├── images/     ← 制作サンプル画像（SVG 6点）・OGP画像
    └── icons/      ← favicon（ブラウザのタブに出る小さなアイコン）
```

---

## 1. ローカルでの起動方法（自分のパソコンで見る）

### 方法A：いちばん簡単

`index.html` をダブルクリックすると、ブラウザで開きます。

### 方法B：サーバーを立てて確認する（公開時に近い状態で確認できます）

Python が入っているパソコンなら、ターミナル（Windows は PowerShell）で次を実行します。

```
cd interior-sns-studio
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` を開きます。
止めるときは、ターミナルで `Ctrl + C` を押します。

> Windows で `python3` が動かない場合は `python -m http.server 8000` を試してください。

---

## 2. GitHub へのアップロード方法

### 方法A：ブラウザだけで行う（初心者向け）

1. [GitHub](https://github.com/) にログインします（アカウントがなければ無料で作成できます）。
2. 右上の「**+**」→「**New repository**」を押します。
3. 「Repository name」に `interior-sns-studio` と入力します。
4. 「**Public**」を選びます（無料プランで GitHub Pages を使うには Public が必要です）。
5. 「**Create repository**」を押します。
6. 次の画面の「**uploading an existing file**」というリンクを押します。
7. `interior-sns-studio` フォルダの**中身**（`index.html`・`style.css`・`script.js`・`README.md`・`assets` フォルダ）を、ブラウザの枠にドラッグ＆ドロップします。
   - フォルダごと入れるのではなく、**中身を入れる**のがポイントです。`index.html` がいちばん上の階層に置かれる必要があります。
8. ページ下部の「**Commit changes**」を押します。

### 方法B：Git コマンドを使う

```
cd interior-sns-studio
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/あなたのユーザー名/interior-sns-studio.git
git push -u origin main
```

---

## 3. GitHub Pages の設定方法

1. GitHub のリポジトリのページを開きます。
2. 上のタブの「**Settings**」を押します。
3. 左メニューの「**Pages**」を押します。
4. 「Build and deployment」の「Source」で「**Deploy from a branch**」を選びます。
5. 「Branch」で「**main**」を選び、フォルダは「**/ (root)**」にして「**Save**」を押します。

> GitHub の画面表示は変わることがあります。名前が少し違う場合は「Pages」「Branch」「main」「root」を目印に探してください。

---

## 4. 公開 URL の確認方法

1. 設定後、1〜数分待ちます。
2. 「Settings」→「Pages」を開き直すと、上部に「Your site is live at ...」と公開 URL が表示されます。
3. URL は通常、次の形です。

   ```
   https://あなたのユーザー名.github.io/interior-sns-studio/
   ```

4. そのURLをスマートフォンでも開き、表示とボタンの動きを確認してください。

---

## 5. Instagram リンクの変更方法

アカウント名を変える場合は、`index.html` を開き、エディタの「**検索→すべて置換**」で次のように置き換えます。

| 検索する文字 | 置き換える文字 |
| --- | --- |
| `yohakuno__room` | 新しいアカウント名（`@` は付けません） |

これで、次の3種類が一度に変わります。

- 「無料で制作相談する」ボタンの DM リンク
  `https://www.instagram.com/direct/new/?username=アカウント名`
- 「Instagram のプロフィール」リンク
  `https://www.instagram.com/アカウント名/`
- 問い合わせセクションに表示される `@アカウント名`

変更後は、保存して GitHub に再アップロードし、公開ページでボタンを押して確認してください。

---

## 6. 制作サンプル画像の差し替え方法

画像は `assets/images/` にあります。

| ファイル名 | 内容 |
| --- | --- |
| `sample-korean.svg` | 韓国風インテリア |
| `sample-beige.svg` | ベージュ系インテリア |
| `sample-natural.svg` | ナチュラル雑貨 |
| `sample-furniture.svg` | シンプル家具 |
| `sample-storage.svg` | 収納用品 |
| `sample-daily.svg` | 生活雑貨 |

### 同じ形式（SVG）で差し替える場合
同じファイル名で上書き保存するだけです。

### JPG や PNG に差し替える場合
1. 画像を `assets/images/` に入れます（**正方形（例：1080×1080px）**がおすすめです）。
2. `index.html` を開き、差し替えたい画像の `src="assets/images/sample-korean.svg"` を、新しいファイル名に書き換えます（例：`sample-korean.jpg`）。
3. 同じ画像は、ページ最上部（ファーストビュー）にも使われています（韓国風・ベージュ系・ナチュラル雑貨の3点）。`sample-korean` などで検索して、**すべて**書き換えてください。

### ご注意
- 現在のサンプルはすべて「自主制作サンプル」として掲載しています。実在のお客様の制作物に差し替える場合は、お客様の許可を得たうえで、「自主制作サンプル」の表記も内容に合わせて変更してください。
- 画像の説明文（`alt="..."`）も、内容に合わせて書き換えてください。

---

## 7. 公開後に行うこと：OGP 画像のURL設定

LINE・X・Facebook などでURLを共有したときに画像を表示するには、`index.html` の次の行を、公開URLを含む形に書き換える必要があります。

```html
<meta property="og:image" content="assets/images/ogp.png">
```

↓（例）

```html
<meta property="og:image" content="https://あなたのユーザー名.github.io/interior-sns-studio/assets/images/ogp.png">
```

必要であれば、次の1行も `<head>` 内の OGP 部分に追加します。

```html
<meta property="og:url" content="https://あなたのユーザー名.github.io/interior-sns-studio/">
```
