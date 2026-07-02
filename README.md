# KOMOREBI DINING Demo Site

飲食店向けホームページ制作サービスの営業・実績提示用に作成した、架空店舗「KOMOREBI DINING」のデモサイトです。
和モダン創作ダイニングを想定し、上品さ、温かみ、予約につながる導線を重視しています。

## 使用技術

- HTML
- CSS
- JavaScript

React、Next.js、外部ライブラリ、外部画像URLは使用していません。
`index.html` をブラウザで開くだけで確認できます。

## ファイル構成

```text
komorebi-dining-demo/
├── index.html
├── style.css
├── script.js
└── README.md
```

## 実店舗向けに変更する項目

- 店名: `KOMOREBI DINING`
- キャッチコピー
- コンセプト本文
- メニュー名、説明、価格
- 営業時間
- 定休日
- 住所
- 電話番号
- 支払い方法
- 席数
- SNSリンク
- 予約ボタンのリンク先
- Google Mapの埋め込み
- 画像プレースホルダー部分の実写真への差し替え
- meta description、OGP文言

変更しやすいように、`index.html` 内へ実店舗向けコメントを入れています。

## Netlifyで公開する方法

1. Netlifyにログインします。
2. 「Add new site」から「Deploy manually」を選びます。
3. `komorebi-dining-demo` フォルダをドラッグ&ドロップします。
4. 公開URLが発行されたら、ブラウザで表示を確認します。
5. 独自ドメインを使う場合は、Netlifyの「Domain management」から設定します。

このサイトは静的ファイルのみで構成されているため、ビルドコマンドは不要です。

## 今後追加できる機能例

- 実写真ギャラリー
- コースメニューページ
- 多言語切り替え
- 予約フォーム
- Google Mapの本番埋め込み
- Instagram投稿の表示
- お知らせ、イベント情報
- FAQ
- アレルギー表記
- Google Analytics、Search Console設定

## 注意

掲載している住所・電話番号・店舗情報はすべて架空のものです。
実店舗に公開する際は、必ず正しい情報へ差し替えてください。
