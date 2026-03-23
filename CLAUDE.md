# CLAUDE.md — TsubokuLabPages プロジェクトガイド

## プロジェクト概要

メディアアーティスト **坪倉輝明 (Teruaki Tsubokura)** のポートフォリオ兼ツール配布サイト。

- **URL:** https://github.teruaki-tsubokura.com
- **ホスティング:** GitHub Pages
- **フレームワーク:** Jekyll (Cayman テーマ)

主な用途:
- VRChat 向けアセット・ツールの紹介とドキュメント
- BOOTH での販売物の案内
- pixivFANBOX サポーター向けコンテンツへの導線
- インタラクティブ Web ツール (税負担シミュレーター・資産取り崩しシミュレーター) のホスティング

---

## ディレクトリ構成

```
TsubokuLabPages/
├── _config.yml              # Jekyll 設定 (テーマ・GA ID)
├── _layouts/default.html    # 共通 HTML テンプレート (OGP / Twitter Card 対応)
├── _includes/
│   └── google-analytics.html # GA4 トラッキングスニペット
├── styles/style.css         # グローバルスタイル (normalize.css + カスタム)
├── images/                  # トップページ用画像アセット
├── index.md                 # トップページ (製品一覧・リンク集)
│
├── claude/                  # Claude AI で作成したツール群
│   ├── simulator/           # 資産取り崩しシミュレーター (React ビルド済み PWA)
│   └── tax-calculator/      # フリーランス向け税負担シミュレーター (Vanilla JS)
│
├── glsl/                    # WebGL / GLSL シェーダーデモ
├── virtualmotionsender/     # Virtual Motion Sender アプリドキュメント
├── vrchaptics/              # VRCHaptics アプリドキュメント
└── ytliveosc/               # YTLiveOSC プライバシーポリシー
```

---

## 技術スタック

| レイヤー | 技術 |
|---|---|
| 静的サイト生成 | Jekyll (GitHub Pages) |
| マークアップ | Markdown, HTML5 |
| スタイリング | CSS3, normalize.css, Google Fonts (Noto Sans JP), Font Awesome v6 |
| インタラクティブツール | Vanilla JavaScript (税計算), React (シミュレーター・ビルド済み) |
| グラフィクス | WebGL / GLSL シェーダー |
| アナリティクス | Google Analytics 4 (G-QLPVK5E83T) |
| デプロイ | GitHub Pages + カスタムドメイン (CNAME) |

---

## 開発ルール

### Jekyll ページ (Markdown)
- フロントマターで `title` と `description` を設定する
- OGP 画像は `_layouts/default.html` の `page.image` で参照される
- 日本語コンテンツが主体。必要に応じて Google Translate リンクを添える

### インタラクティブツール (`claude/` 配下)
- **tax-calculator:** `js/simple-script.js` が計算ロジック、`js/simple-charts.js` がグラフ描画
- **simulator:** React アプリをビルド済みで配置。ソース変更時は別途 React 環境でビルドして `static/` を更新する
- 新ツールを追加する場合は `claude/<tool-name>/` 以下に配置し、`index.md` (またはindex.html) を作成する

### スタイル
- グローバルスタイルは `styles/style.css` を編集する
- 各ツール固有のスタイルはそのツールのディレクトリ内 `css/style.css` に閉じる

### 画像・アセット
- トップページ用: `images/`
- ツール固有: 各ツールディレクトリ内 `images/`
- 画像は web 向けに最適化 (WebP 推奨、JPG/PNG 可)

### Analytics
- `_config.yml` の `google_analytics` キーと `_includes/google-analytics.html` の両方に GA4 ID が設定されている。ID 変更時は両方を更新すること

---

## ビルド・デプロイ

```bash
# ローカルプレビュー (Jekyll が必要)
bundle exec jekyll serve

# GitHub Pages へのデプロイ
git push origin master   # main ブランチへの push で自動デプロイ
```

> `claude/simulator/` は React のビルド成果物を直接コミットしているため、Jekyll ビルドの対象外。

---

## 主要プロジェクト概要

### Virtual Motion Sender
iPhone / Android の姿勢センサーを使って VR モーションデータを PC に送信するアプリ。
ドキュメント: `virtualmotionsender/index.md`

### VRCHaptics
bHaptics 社の触覚スーツを VRChat アバターと連携させるアプリ。
ドキュメント: `vrchaptics/index.md`

### YTLiveOSC
YouTube Live のコメントを OSC プロトコルで送信するツール。
プライバシーポリシー: `ytliveosc/privacy-policy.md`

### 税負担シミュレーター
フリーランス向けの所得税・社会保険料の実質負担率を計算・可視化するツール。
場所: `claude/tax-calculator/`

### 資産取り崩しシミュレーター
インデックス投資の取り崩し計画を試算する PWA。
場所: `claude/simulator/`
