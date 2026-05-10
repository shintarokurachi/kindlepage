# Kindle 紙ページ推定

> *A small reckoning tool for citing Kindle reads in academic work.*

Kindle で読んだ箇所が、紙版でおおよそ何ページに当たるかを概算するブラウザ完結のツールです。学術論文の引用作業で「Kindle の `21%` は紙版でいうとどのあたりか?」という、地味だが手間のかかる問題を軽くするために作りました。

## デモ

GitHub Pages で公開する場合: `https://shintarokurachi.github.io/kindle-page-estimator/`

ローカルで試す場合は `index.html` をブラウザで開くだけです。ビルド不要、依存ゼロ。

## 特徴

- **ISBN から総ページ数を自動取得** — [openBD](https://openbd.jp/) 経由で和書の書誌情報を引きます (API キー不要)
- **2 つの入力モード** — Kindle 画面右下の `21%` 表示をそのまま入れる方式と、`76 / 263` のページ表示方式の両方に対応
- **誤差を明示した推定範囲** — 単一の値ではなく `pp. 67–73 (推定)` の形で出力。引用脚注にそのまま使える形式です
- **完全クライアントサイド** — スクリーンショットや書誌情報を外部に送信・保存しません。ブラウザ内で完結します
- **依存ライブラリなし** — Vanilla HTML / CSS / JavaScript のみ。`index.html` 一枚で動きます

## 使い方

1. ISBN (10 桁または 13 桁) を入力 → 「openBD で総ページ数を取得」をクリック
2. openBD に未登録の本は、紙版の総ページ数を手動入力 (上書きも可)
3. Kindle 画面右下の `%` 表示、または「○ / ○」のページ表示を入力
4. 推定ページが ±5% の範囲つきで表示されます

## 仕組み

きわめて単純な線形補完です:

```
推定ページ = round(Kindle上の進捗率 × 紙版総ページ数)
誤差範囲   = ±max(3, 紙版総ページ × 5%)
```

精度を割り切って単純さを優先しています。理由は次節。

## 精度と限界

この推定は **目安** であって、引用ページの確定値ではありません。以下の理由で誤差が生じます:

- **前付け・巻末の扱い** — Kindle の `%` 表示は序文・目次・注・索引・奥付などを含むことが多く、本文ページのみで数える紙版ページとは厳密には一致しません
- **本ごとの内部構造の差** — 図版が多い本、注釈が長い本などでは、ページ密度が場所によって変わります
- **ASIN と ISBN の対応** — Kindle 版と紙版で版が異なる場合、そもそも紙版にその箇所が存在しないこともあります

正式な引用には、図書館・書店等で紙版の該当ページを確認することを推奨します。本ツールはあくまで「該当ページの当たりをつける」ための補助です。

### 精度を上げたい場合

章扉のような既知のアンカー (例: 「第3章は紙版 80 ページ、Kindle で 25%」) が分かっていれば、それを起点に手で補正することで誤差を大幅に減らせます (この区分線形補正機能は今後の拡張候補です)。

## 技術スタック

- HTML5 / CSS3 / Vanilla JavaScript
- [Google Fonts](https://fonts.google.com/) — Noto Serif JP, EB Garamond
- [openBD API](https://openbd.jp/) — 書誌情報取得

ビルドツールもパッケージマネージャも使っていません。

## ローカル開発

```bash
git clone https://github.com/shintarokurachi/kindle-page-estimator.git
cd kindle-page-estimator
# どのブラウザでも index.html を直接開けば動きます
open index.html
```

軽量なローカルサーバを立てたい場合:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## GitHub Pages での公開

1. リポジトリの Settings → Pages
2. Source を `Deploy from a branch` に
3. Branch を `main` / `(root)` に設定して保存
4. 数分後に `https://<username>.github.io/<repo>/` で公開されます

## 今後の拡張アイデア

実装するかは未定ですが、メモとして:

- [ ] 章扉アンカーによる区分線形補正
- [ ] 引用文を貼ると Google Books 全文検索で確定ページを引く機能 (和書の収録率次第)
- [ ] localStorage による「読み中の本」の複数保持
- [ ] スクリーンショット画像から OCR で `%` を自動抽出 (Tesseract.js など)

Pull Request 歓迎です。

## 謝辞

書誌データの取得には [openBD](https://openbd.jp/) を利用しています。版元ドットコムおよびカーリル両社による、書誌情報のオープン化の取り組みに深く感謝します。

## ライセンス

MIT License. 詳細は [LICENSE](./LICENSE) を参照してください。

## 作者

倉地真太郎 (Shintaro Kurachi)
明治大学政治経済学部 准教授 / Roskilde University Visiting Researcher (2026–2027)

---

*Made with ユング — an AI collaborator named after the AI character in a Godzilla anime who derives answers independently and helps save humanity. The aspiration is the same here, on a much smaller scale.*
