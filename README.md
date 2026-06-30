# KOMOREBI ROASTERY — Landing Page

架空のスペシャルティ・コーヒー焙煎所 **KOMOREBI ROASTERY** の、動きを重視した単一ファイルのブランドLPです。木漏れ日のような温かい配色と、品のあるモーションでブランドの世界観を表現しています。検証案件のため、店名・価格・実績・画像はすべてダミーです。

## 特徴・制約

- **単一HTMLファイル / 依存ゼロ / 手書きCSS**（フレームワーク不使用）
- 外部参照は **Google Fonts** と **Unsplash の画像**のみ（画像は `background-image`＋温色グラデーションのフォールバック付きで、読み込み失敗時もデザインが破綻しない）
- **絵文字なし**、アクセシビリティ（a11y）を一貫して維持
- ビルド不要。`index.html` を**ダブルクリックでブラウザ表示**できます

## デザイントークン（正本）

設計の正本は [`design-tokens.md`](./design-tokens.md)。要約:

- 配色: 背景 `#F4ECE1`（クリーム）／文字 `#2A1A12`／反転面 `#241710`（焙煎色）／アクセント `#C2552B`（ロースト・オレンジ）＋ `#D9A066`（キャラメル）
- フォント: 見出し **Fraunces**（可変セリフ）／本文 **Inter**
- 見出しは `clamp()`、余白は 8px ベース、角丸 10/16/26px

## 実装している動き（バニラJS・依存ゼロ）

- スクロール進捗バー（rAF）
- カスタムカーソル追従（rAF + lerp、`pointer:fine` のみ・リンク上で拡大）
- スクロール出現フェード（IntersectionObserver・一度だけ・stagger）
- ヒーロー／ストーリー画像のパララックス（rAF）
- 無限マーキー（`prefers-reduced-motion` で停止）
- 数値カウントアップ（easeOutCubic）
- シングルオリジンの**横スクロール**（scroll-snap＋ドラッグ）
- メニューの**タブ**（roving tabindex・矢印/Home/End キー）
- FAQ **アコーディオン**（`aria-expanded` ＋ `grid-template-rows: 0fr→1fr`）
- ギャラリーの**チルト**（マウス位置で3D傾斜）とホバーズーム
- マグネットなプライマリボタン
- モバイルは**ドロワー**（`aria-expanded`＋フォーカストラップ＋Escで閉じる）
- `prefers-reduced-motion: reduce` で全アニメ・カーソル・パララックスを無効化、`noscript` フォールバックあり

## ローカルでの開き方

```bash
# そのまま開く: index.html をダブルクリック

# もしくは簡易サーバー
python -m http.server 8000
# http://localhost:8000/index.html
```

## 検証結果（375 / 768 / 1440px）

- 1440: 余白広めの全体構成、横スクロール／タブ／数値帯まで整然。横溢れなし。
- 768: ストーリー縦積み・ステップ/数値が2カラムへ再構成。横溢れなし。
- 375: ドロワーナビ・全要素1カラム・ギャラリー2カラム。横溢れ／見切れなし。

`overflow-x: clip` を予防的に適用し、見出しは `clamp()` で font-size を明示しています。
