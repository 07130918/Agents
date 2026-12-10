# Figma-to-Code ワークフロー

Figmaデザインを起点にフロントエンド実装を行うパターン集。単にピクセル通りにコピーするのではなく、既存デザインシステム(Chakra UI token, 既存コンポーネント)に合わせて実装するのが目的。

## 基本原則

- ✅ Figmaのhex値を直接使わず、token/theme値にマッピングする
- ✅ 既存コンポーネント(Button, Input, Dialog)があれば優先的に再利用する
- ✅ レスポンシブ対応(SP/PC)はFigmaに両方なくても自分で判断する
- ❌ Figmaのスタイルをinline styleで1:1書き写すのはアンチパターン

## 標準取得フロー

### 1. 使う tool を確認する
Figma MCP は接続しているサーバーによって tool 名と引数が違う。利用中の CLI で提供される Figma tool の schema を確認してから使い、tool 名を推測しない。例えば `get_figma_data` と `download_figma_images` だけを提供するサーバーでは、スクリーンショットやデザインシステム検索の tool はない。

### 2. Figma URL から対象 node を取得する
Figma URL `https://www.figma.com/design/<fileKey>/...?node-id=<nodeId>` から fileKey と nodeId を取り出し、対象 node のレイアウト・色・テキストを取得する。アイコン・画像アセットは画像取得用の tool でダウンロードする。

## 実装パターン

### パターン1: 新規コンポーネント実装
```
1. 対象 node を nodeId 指定で取得し、レイアウト・色・フォント・スペーシングを把握する
2. コードベースで類似の既存コンポーネントを探す
3. 既存コンポーネントがあれば → 差分のみ実装
   なければ → Chakra UI の primitive (Box/Stack/Flex) で組む
4. アイコン・画像だけを画像取得用の tool でダウンロードする
```

### パターン2: Figma→Chakra UI token 変換

| Figma | Chakra UI v3 |
|---|---|
| `fill: #FFFFFF` | `bg="white"` or semantic token `bg="bg"` |
| `fontSize: 16px` | `fontSize="md"` |
| `lineHeight: 24px` (16px 本文) | `lineHeight="moderate"` (1.5) |
| `padding: 16px 24px` | `py={4} px={6}` (4px基準) |
| `gap: 8px` | `gap={2}` |
| `borderRadius: 8px` | `borderRadius="lg"` |
| `boxShadow: 0 2px 4px rgba(...)` | `boxShadow="sm"` |

### パターン3: レスポンシブ判断
Figmaに1画面だけの場合の方針:
- 横幅 > 768px のデザイン → PC 想定。`{base: ..., md: ...}` でSP時スタックに
- 横幅 < 500px のデザイン → SP 想定。PCはコンテナ最大幅を設定
- 既存プロジェクトの breakpoint (Chakra UI のデフォルト or 上書き設定) に従う

## 注意点・落とし穴

### ⚠️ fileKey と nodeId の抽出
URL: `https://www.figma.com/design/ABC123XYZ/ProjectName?node-id=12-345`
- fileKey = `ABC123XYZ`
- nodeId = `12:345` (`-` を `:` に置換が必要な場合あり)

### ⚠️ レスポンス肥大化
大きなページを丸ごと取得するとトークン消費が激しい。
- 特定の node-id を指定して部分取得する
- 親 frame を浅く取得して構造を把握し、必要な子 node だけを nodeId 指定で取り直す

### ⚠️ アイコンは SVG 化して import
ダウンロードしたアイコンは:
- SVG なら `react-icons` 等と同様に ReactComponent として import
- PNG/JPG は `/public/` へ配置 → `next/image` の `<Image>` で表示

### ⚠️ デザインシステム違反を検出
Figma で token 外の色 (e.g. `#F3F4F5`) が使われていたら、デザイナーに確認するかまたは既存tokenで近似する。勝手にhex値をハードコードしない。

### ⚠️ Figma アクセス権
取得が認証エラーになったら、Figma MCP の認証設定 (アクセストークンやログイン) の更新をユーザーへ依頼する。

## 他スキルとの連携

- UI設計が自由度高い場合 → `frontend-design` スキルも併用 (AI美学を避けたクラフト設計)
- Chakra UI v3 特有の prop 変更対応 → `react-chakra-ui` スキル参照
- Next.js App Router での配置 → プロジェクトのルーティング規約を確認

## 実装完了後の検証

- `chrome-devtools-mcp` スキルで `take_screenshot` → Figmaスクリーンショットと並べて差分確認
- Figmaの余白・サイズと実装のピクセル値が大きくズレていないか
