# n5-nam — ナーム編 N5（JLPT N5 self-study quizzes, in Thai）

タイの高校生向け JLPT N5 自習教材「ナーム編」の配布リポジトリ。
各ファイルは **1回分＝1つのHTML** で完結し、フォントも埋め込まれているため
**オフラインでも動きます**。

## 生徒への配布URL

```
https://<ユーザー名>.github.io/n5-nam/
```

このURLが「ホーム」です。**一度決めたら変更しません。**
LINEのノート／アナウンスに固定してください。

## 構成

```
n5-nam/
├── index.html              ← 目次（ホーム）。回を追加したら EPS に1行足す
├── n5-nam-ep01.html
├── n5-nam-ep02.html
│   …
├── n5-nam-ep15.html
├── audio/                  ← 音声（未着手）
├── .nojekyll               ← GitHub Pages に余計な加工をさせない
└── README.md
```

## ファイル名の規約（変更しないこと）

- `n5-nam-ep` ＋ **2桁ゼロ埋め** ＋ `.html`（例：`n5-nam-ep03.html`）
- **すべて小文字。** GitHub Pages は大文字小文字を区別するため、
  `EP03` や `N5-Nam-Ep03.html` はリンク切れになります
- `index.html` は各回を**相対パス**で参照します（`var BASE=''`）。
  したがって **全ファイルを同じ階層に置くこと**

## アップロードするHTMLについて

**フォントを埋め込んだ完全版（1ファイル 約200KB）を上げてください。**
`strip_fonts.py strip` をかけた軽量版（約64KB）は作業用であり、
生徒の端末では**文字が正しく表示されません**。

## 進捗データ

生徒の得点・実施日は各自の端末の `localStorage`（キー `nam_epNN`）にのみ保存されます。
サーバにも、このリポジトリにも、一切送信・保存されません。

## フォントのライセンス

埋め込みフォントは SIL Open Font License 1.1 です。

- Klee One — © Fontworks Inc.
- Sarabun — © Cadson Demak

いずれも OFL のもとで再配布可能です。`LICENSES/` にライセンス全文を置いています。

## 注意

このリポジトリは **Public** です。生徒の氏名・成績・個人情報は絶対に置かないでください。
