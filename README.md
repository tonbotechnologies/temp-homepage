# Tonbo Technologies homepage

日本語の静的な1ページサイトです。実行時の依存パッケージ・外部フォント・ビルド処理はありません。紹介文の改行制御だけに小さいインラインJavaScriptを使用しています。

## プレビュー

`index.html` を直接開くか、次のコマンドを実行して http://localhost:4173 を開いてください。

```sh
python3 -m http.server 4173
```

同じWi-Fiの携帯から確認する場合は `--bind 0.0.0.0` を追加し、MacのLANアドレスを開きます。

## ファイル

- `index.html`：本文・セマンティックな構造・検索と共有用のメタ情報・構造化データ。
- `style.css`：整形済みの共通スタイルとレスポンシブレイアウト。
- `logo.svg`、`favicon.svg`：ロゴとファビコン。
- `profile.jpg`：プロフィール写真。920 × 1150pxの解像度を保ったプログレッシブJPEG。
- `og-image.png`：SNS共有用画像（1200 × 630px）。初期表示では読み込みません。
- `apple-touch-icon.png`：ホーム画面追加用アイコン（180 × 180px）。
- `robots.txt`、`sitemap.xml`：クロール設定と正規URLの一覧。
- `CNAME`：GitHub Pagesの既存の独自ドメイン設定。

このディレクトリを静的ホスティングで配信できます。監査ツール・レポートはこのディレクトリに含めていません。

## HTMLとCSS

ページの主題は `h1`、代表・チーム・お問い合わせは `h2`、代表の略歴は `h3` です。氏名はプロフィール内の段落として扱い、同じ役割の見出しに `.section-title` を共用しています。略歴は順序付きリストと `time`、連絡先は `address`、公式リンクは `nav` 内のリストです。

縦に並ぶ要素のGrid設定と共通間隔をまとめ、2列の行は `.split-layout`、折り返す公式リンクはFlexboxで配置します。列幅・列間隔はCSS変数で共有しています。文字サイズは基本 `1rem`、氏名のみ `1.5rem`。見出しはコントラスト確保のため `#737373`、本文はロゴと同じ `#686868` です。

## 紹介文の改行

`data-sentence-layout` を付けた段落の各 `span` が1文です。会社紹介とチーム紹介で共用し、段落ごとに独立して判定します。すべての文が1行に収まる場合だけ文ごとに改行し、1文でも折り返す場合は通常の段落に戻します。

実際のフォントで描画した行の高さをまとめて計測し、その後に表示を切り替えます。幅が変わった段落だけを再計測し、フォントの読み込み完了時にも更新します。JavaScriptが無効な場合は通常の段落です。

info-rowの見出しは2列表示時だけ中央揃えです。620px以下の1列表示では左揃えに戻り、プロフィールの見出しには影響しません。

## 写真の差し替え

縦横比 **4:5** でクロップし、`profile.jpg` を差し替えてください。画像はこの1枚だけを使います。サイズを変えた場合はHTMLの `width`・`height` も実際のピクセル数に合わせて更新します。

表示幅はPCで256px、タブレットで224px、携帯で240pxです。`width`・`height` で表示前にも領域を確保し、復号は非同期にしています。初期表示に入るため遅延読み込みは行いません。

2026年12月7日の最適化では、解像度を変えずJPEGを再圧縮し、164,658 bytesから55,162 bytesへ削減しました。差し替え時も、画質を確認しながら容量を抑えてください。配信用の別画像を作る必要はありません。

## SEOと共有

正規URLは **https://tonbotechnologies.co.jp/** です。canonical・OG URL・構造化データ・サイトマップで統一しています。ドメイン変更時はこれらと `robots.txt`・`CNAME` をまとめて更新してください。

- 日本語のタイトルと説明文、`lang="ja"`。
- Open Graph・Xカードのタイトル、説明、共有画像と代替テキスト。
- `Organization` と `WebSite` のJSON-LD。名称・代表・メール・公式アカウントを掲載。
- `robots.txt` はクロールを許可し、1ページのサイトマップを案内。

本文や公式アカウントを変更した場合は、メタ情報と構造化データの対応する内容も更新します。未確定の所在地や法人番号などは掲載していません。

公開後は以下を確認します。

1. 正規URLで更新版が表示され、HTTPS・robots.txt・sitemap.xml・共有画像が取得できること。
2. Google Search Consoleで所有権を確認し、`sitemap.xml` を送信すること。
3. URL検査と構造化データの検証、本番URLでのLighthouse再測定。

本番はGitHub Pagesです。キャッシュ期間や圧縮などのHTTPヘッダーはホスティング側の設定に依存し、ローカルの簡易HTTPサーバーでは再現されません。LighthouseのSEOスコアは基本的な技術チェックであり、検索順位やインデックス登録の保証ではありません。

参考：

- https://developers.google.com/search/docs/appearance/structured-data/organization
- https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
- https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap

## Lighthouse実測

2026年12月7日、Lighthouse **13.7.0**、ローカルの最新版をChromeの一時プロファイルで測定しました。モバイルはデフォルトのシミュレーション、デスクトップは `--preset=desktop` です。

| 項目 | モバイル | デスクトップ |
| --- | --- | --- |
| Performance | 100 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 100 | 100 |
| SEO | 100 | 100 |
| LCP | 0.8秒 | 0.2秒 |
| CLS | 0 | 0 |
| TBT | 0ms | 0ms |

変更前のモバイルAccessibilityは95で、薄い見出しのコントラスト不足を修正しました。その他の主要3項目は変更前も100でした。

再測定例（監査ツールは配信サイトに不要です）：

```sh
npx lighthouse http://localhost:4173/ --output=html --output-path=/tmp/tonbo-mobile.html
npx lighthouse http://localhost:4173/ --preset=desktop --output=html --output-path=/tmp/tonbo-desktop.html
```

本文・略歴は確定済みの内容を維持しています。法人化後は案内文を更新してください。

## モバイルの略歴

620px以下では略歴全体で判定します。全項目の説明がそれぞれ1行に収まる場合だけ、全項目を年と説明の2段にします。1項目でも説明が折り返す場合は、全項目を年と説明を続けた通常の文章として表示します。フォントを縮めたり、横にはみ出す1行に固定したりはしません。PCでは年・説明の2列配置を保ちます。

## 色とコントラスト

最適化時に変更した色は見出しだけです。白背景で `#999999`（2.85:1）から `#737373`（4.74:1）にしました。ロゴ・本文の `#686868`（5.57:1）、リンクの `#426c75`（5.78:1）は維持しています。見出しも16pxなのでWCAG AAの通常文字の基準4.5:1を適用します。ロゴそのものはこの文字コントラスト要件の対象外です。

`og-image.png` はSNSなどでURLを共有した際のカード画像です。通常の本文には表示せず、共有先がメタ情報を読み取って利用します。
