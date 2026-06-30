# KOMOREBI ROASTERY — Design Tokens（正本）

架空のスペシャルティ・コーヒー焙煎所 **KOMOREBI ROASTERY** のブランドLP。
方針: 木漏れ日のような温かさと、職人の静かな手仕事。上質・余白広め・過剰装飾なし。動き（モーション）はリッチだが品よく。

---

## 1. カラー（hex）

| トークン | 値 | 用途 |
|----------|-----|------|
| `--cream` | `#F4ECE1` | ページ背景（生成りのクリーム） |
| `--paper` | `#FBF6EE` | カード／面 |
| `--sand` | `#EBE0D1` | 薄いセクション背景 |
| `--espresso` | `#241710` | 反転セクション・主要テキスト（濃い焙煎色） |
| `--bean` | `#3E2618` | 見出し・濃色面のサブ |
| `--ink` | `#2A1A12` | 本文 |
| `--muted` | `#7C6B5C` | 補助テキスト |
| `--line` | `#E0D3C2` | 罫線・境界 |
| `--accent` | `#C2552B` | アクセント（ロースト・オレンジ／CTA） |
| `--accent-ink` | `#A4421F` | アクセント濃（hover） |
| `--caramel` | `#D9A066` | 第2アクセント（キャラメル・装飾グラデ） |
| `--paper-ink` | `#E9DDCD` | 濃色面の上の本文 |

コントラスト目安: `--ink` on `--cream` ≈ 12:1、`--muted` on `--cream` ≈ 4.7:1、白 on `--accent` ≈ 4.6:1（WCAG AA 以上）。

## 2. フォント（Google Fonts）

- 見出し: **Fraunces**（オプティカル可変の現代的セリフ／上質で表情がある）
- 本文・UI: **Inter**（高可読サンセリフ）
- `preconnect` + `display=swap`。

## 3. タイポグラフィ・スケール

`clamp()` で流体化。見出しは詰めた行間、和欧混植を考慮。

| 役割 | size (clamp) | line-height | letter-spacing | weight |
|------|--------------|-------------|----------------|--------|
| Display (h1) | `clamp(2.8rem, 1.6rem + 5.4vw, 6rem)` | 1.02 | -0.02em | 400（セリフ） |
| H2 | `clamp(2rem, 1.4rem + 2.6vw, 3.2rem)` | 1.08 | -0.015em | 400 |
| H3 | `clamp(1.2rem, 1.05rem + 0.6vw, 1.5rem)` | 1.3 | -0.01em | 500 |
| Lead | `clamp(1.08rem, 1rem + 0.5vw, 1.35rem)` | 1.6 | 0 | 400 |
| Body | `1rem` | 1.75 | 0 | 400 |
| Eyebrow | `0.78rem` | 1.4 | 0.22em（uppercase） | 600 |

## 4. 余白スケール（8pxベース）

`--s-1:4` `--s-2:8` `--s-3:12` `--s-4:16` `--s-5:24` `--s-6:32` `--s-7:48` `--s-8:64` `--s-9:96` `--s-10:128`（px）。
セクション縦余白: PC `--s-10` / モバイル `--s-9`。コンテナ最大幅 `1240px`。

## 5. 角丸・影・境界

- radius: `--r-1:10` `--r-2:16` `--r-3:26` `--r-full:999`（px）
- shadow: `--shadow-1:0 2px 8px rgba(36,23,16,.06)`、`--shadow-2:0 30px 60px -24px rgba(36,23,16,.34)`
- border: `1px solid var(--line)`

## 6. セクション構成と順序

1. Header（透過→スクロールで地色／進捗バー／モバイルはドロワー：aria＋フォーカストラップ）
2. Hero（全画面・大セリフ見出し・背景写真＋湯気SVG・パララックス・スクロール誘導）
3. Marquee（無限スクロールの帯）
4. Story（紹介・パララックス画像）
5. Origins（**横スクロール**のシングルオリジン紹介：scroll-snap・ドラッグ可）
6. Brewing（淹れ方3ステップ・スクロール出現）
7. Numbers（実績数字・カウントアップ／濃色面）
8. Menu（**タブ**：エスプレッソ／フィルター／豆）
9. Gallery（画像グリッド・ホバーズーム＋チルト）
10. FAQ（**アコーディオン**）
11. CTA + Contact（予約・注文のダミーフォーム）
12. Footer

## 7. モーション言語

- **スクロール進捗**: 上端のプログレスバー（rAF）。
- **カスタムカーソル**: 追従ドット（rAF+lerp、`pointer:fine` のみ、リンク上で拡大）。
- **出現**: `[data-fade]` を IntersectionObserver で一度だけ、`translateY(20px)→0`、`.6s cubic-bezier(.2,.7,.2,1)`、stagger。
- **パララックス**: Hero／Story 画像を `data-parallax` でスクロール連動（rAF）。
- **マーキー**: 無限ループの帯（CSS animation、reduced-motionで停止）。
- **ホバー**: カード微浮上＋影、画像ズーム、リンク下線伸長、ボタンはマグネット（rAF+lerp）。
- **チルト**: ギャラリーカードをマウス位置で3D傾斜（rAF）。
- **数値**: カウントアップ `easeOutCubic` 約1.5s。
- **無効化**: `prefers-reduced-motion: reduce` で全アニメ・カーソル・パララックス・スムーススクロールを停止。

## 8. アクセシビリティ方針

- スキップリンク、`:focus-visible` リング（`--accent`）、ランドマーク（header/nav/main/footer）。
- タブ＝`role=tablist/tab/tabpanel`＋矢印キー、アコーディオン＝`aria-expanded`＋`aria-controls`、ドロワー＝`aria-expanded`＋フォーカストラップ＋Esc。
- 横スクロールはネイティブ（キーボード/タッチで操作可、`aria-label`）。
- 画像は意味に応じた `alt`（装飾は `aria-hidden`）、フォームは `label` 紐付け＋必須明示。
- カスタムカーソルは `pointer:fine` 限定かつ実ポインタを消さない（補助表現）。`noscript` フォールバックを用意。

## 9. 画像

ヒーロー／オリジン／ギャラリーは Unsplash の写真を `background-image` で使用し、**下層に温色グラデーションのフォールバック**を敷く（読み込み失敗時もデザインが破綻しない）。差し替え時はURLを変更。
