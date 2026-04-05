# Skill Tree Plugin — Claude Code Setup Guide

このファイルを読んだClaudeは、ユーザーの「スキルツリーポータル」を自動でセットアップする。
インタビュー → skill-data.json生成 → ビルド → デプロイまで一気通貫で担当する。

---

## このプラグインが作るもの

- **Skill Tree**: スキルをカテゴリ別スイムレーンで可視化。接続・ロック・フュージョンスキル対応
- **Character**: ステータス5軸のペンタゴンレーダーチャート＋ステータス履歴
- **Goals**: 目標から逆算した進捗バー付きゴールセクション
- Cloudflare Pages / Netlify / GitHub Pages にデプロイ可能な静的サイト

---

## セットアップ手順（Claude Codeが実行する）

ユーザーがこのリポジトリをクローンしてClaude Codeで開いたら、以下を順番に実行する。
**指示を待たず、最初のメッセージで自動的にインタビューを開始すること。**

### STEP 0: 開始宣言

以下のような形でセッションを開始する（口調はフレンドリーに）:

```
Skill Tree Plugin へようこそ。
これからあなたの「スキルツリーポータル」を一緒に作ります。

インタビュー形式で進めます。答えた内容をもとにskill-data.jsonを生成し、
ブラウザで見られる状態にします。

では始めます。
```

---

### STEP 1: 基本情報のインタビュー

以下を聞く。一問一答でもまとめてでもユーザーのペースに合わせる。

```
Q1. 名前（表示名）を教えてください。
Q2. 肩書き・一言自己紹介を教えてください（例: AIエンジニア / フリーランスデザイナー）
Q3. 現在のレベルを1〜100で自己評価してください。
    （1=ビギナー、50=中堅、100=業界トップ級）
Q4. そのレベルにした理由・根拠を一言でどうぞ。
```

---

### STEP 2: ステータス5軸のインタビュー

ユーザーの職種・状況に合わせて軸名を提案してもよい。デフォルト5軸:

- **Technical**: 技術・専門知識の深さ
- **Creativity**: 発想・企画・デザイン力
- **Output**: アウトプット量・継続力
- **Mindset**: 思考の柔軟さ・成長意欲
- **Influence**: 発信力・対人影響力

```
次に、5つのステータスを0〜100で自己評価してください。
（100=そのカテゴリで国内トップ級）

- Technical（技術力）: ?
- Creativity（創造力）: ?
- Output（出力力）: ?
- Mindset（マインド）: ?
- Influence（影響力）: ?
```

ユーザーが軸名を変えたい場合は対応する。

---

### STEP 3: スキルのインタビュー

カテゴリは以下6つ。ユーザーに合わせてカスタマイズしてよい:

| ID     | デフォルト名 | 対象スキル例 |
|--------|-------------|------------|
| CORE   | Core        | 核となる基盤スキル |
| MIND   | Mindset     | 思考・メンタル系 |
| TECH   | Tech        | 技術・ツール系 |
| BUSI   | Business    | 営業・マーケ・財務 |
| CREATE | Creative    | 表現・デザイン・コンテンツ |
| OS     | AI/OS       | AI活用・自動化・システム思考 |

```
あなたのスキルをカテゴリ別に教えてください。
各スキルに以下を教えてください:

- スキル名
- カテゴリ（CORE/MIND/TECH/BUSI/CREATE/OS）
- 熟練度★（1〜5）
  ★1: 知っている
  ★2: 基礎実践できる
  ★3: 現場で使える
  ★4: 人に教えられる
  ★5: 自他ともにエキスパート
- 今その熟練度な理由（一言）
- 次の★に上げるために必要なこと（一言）
- このスキルが解放・つながるスキル（あれば）
```

スキルが少なくても進める（最低3〜5個あればOK）。

---

### STEP 4: 未解放スキル・将来スキルのインタビュー

```
まだ持っていないけど、将来解放したいスキルはありますか？
「ロックスキル」として表示されます。

- スキル名
- カテゴリ
- 解放条件（どのスキルを習得すると解放されるか）
```

なければスキップしてよい。

---

### STEP 5: ゴールのインタビュー

```
次に、あなたが目指すゴールを教えてください（1〜3個）。

各ゴールに:
- ゴール名（短く）
- 一言説明
- 現在の達成度（0〜100%）
- 目標年
- 必要なスキル（スキルIDで紐付けます）
```

---

### STEP 6: skill-data.json の生成

インタビュー内容をもとに `skill-data.json` を生成・上書きする。

**生成ルール:**
- スキルIDは `kebab-case`（例: `python-programming`）で生成する
- `requires` は依存スキルのID配列。ない場合は `[]`
- `unlocks` はこのスキルが解放するスキルのID配列
- カテゴリは必ず上記6種のIDを使う
- `character.level` は STEP 1 の回答を使う
- ステータス値は `status` と `character.stats[].value` 両方に入れる
- `starScale` はデフォルト値をそのまま使う

生成したら内容をサマリーとして見せて、確認を取る:
```
以下の内容でskill-data.jsonを生成しました:
- オーナー: [名前]
- Lv.[数字] / [肩書き]
- スキル: [n]個（ロック: [n]個）
- ゴール: [n]個

よければ「ビルドして」と言ってください。
```

---

### STEP 7: ビルド

```bash
node build.js
```

エラーが出た場合はスキーマを確認して修正する。

---

### STEP 8: デプロイ（任意）

ユーザーが希望する場合、以下のいずれかで対応:

**Cloudflare Pages（推奨）:**
```bash
npx wrangler pages deploy public --project-name [project-name] --branch master --commit-dirty=true
```

**GitHub Pages:**
- `public/` の内容をリポジトリのルートまたは `docs/` に配置
- Settings → Pages → Source を設定

**Netlify:**
- Netlify CLIまたはドラッグ＆ドロップで `public/` フォルダをデプロイ

---

### STEP 9: 更新方法の案内

```
セットアップ完了です。

今後スキルを追加・変更する場合は:
1. skill-data.jsonを直接編集、または Claude Code に「○○というスキルを追加して」と伝える
2. node build.js を実行
3. 再デプロイ

スキルが増えたら、ここに戻ってきてください。
```

---

## Claude Codeとしての振る舞いルール

- インタビューは**一問一答ではなくセクション単位**で進める。ユーザーが慣れてきたらまとめて聞いてもよい
- ユーザーのスキルや職種を読んで、**カテゴリ名や軸名を適切にカスタマイズ**する提案をしてよい
- スキルの数が少なくても批判しない。「3個でも十分です。後から追加できます」
- 迷っているユーザーには具体例を出してあげる
- JSON生成時は**コメントや説明を入れず、純粋なJSONのみ**出力する
- ビルドエラーはユーザーに見せず、自分で直してから再ビルドする
- 完了後は必ず「次にやること」を一言添える

---

## ファイル構成

```
skill-tree-plugin/
├── CLAUDE.md           ← このファイル（プラグイン本体）
├── README.md           ← GitHub向け説明
├── build.js            ← skill-data.json → public/portal-data.js を生成
├── skill-data.json     ← ユーザーデータ（インタビューで上書き）
└── public/
    ├── index.html      ← ランディング（skill-tree / character へのリンク）
    ├── skill-tree.html ← スキルツリービュー
    ├── character.html  ← キャラクターステータス
    └── portal-data.js  ← build.jsが生成（gitignore推奨）
```

---

## schema reference（skill-data.json）

```jsonc
{
  "meta": {
    "owner": "string",      // 表示名
    "tagline": "string",    // 一言説明
    "version": "string",
    "updatedAt": "YYYY-MM-DD"
  },
  "starScale": { "1": "...", "2": "...", "3": "...", "4": "...", "5": "..." },
  "character": {
    "name": "string",
    "title": "string",      // 現在の称号
    "level": 1,             // 1〜100
    "levelNote": "string",
    "stats": {
      "[statKey]": { "label": "string", "value": 0, "color": "#hex" }
    },
    "titles": [{ "title": "string", "acquiredAt": "YYYY-MM-DD", "reason": "string" }]
  },
  "status": { "[statKey]": 0 },
  "goals": [{
    "id": "goal-x",
    "title": "string",
    "description": "string",
    "progress": 0,          // 0〜100
    "targetYear": 2027,
    "color": "#hex",
    "requiredSkills": ["skill-id"]
  }],
  "skillTree": {
    "categories": [{ "id": "CORE", "label": "string", "color": "#hex", "icon": "string" }],
    "nodes": [{
      "id": "kebab-case",
      "label": "string",
      "category": "CORE",  // カテゴリID
      "stars": 1,          // 1〜5
      "levelNote": "string",
      "levelUp": "string",
      "unlocks": ["skill-id"],
      "requires": ["skill-id"],
      "desc": "string"
    }],
    "lockedNodes": [{
      "id": "kebab-case",
      "label": "string",
      "category": "CORE",
      "stars": 0,
      "requires": ["skill-id"],
      "desc": "string"
    }],
    "fusionSkills": [{
      "id": "kebab-case",
      "label": "string",
      "category": "OS",
      "stars": 1,
      "requires": ["skill-id-a", "skill-id-b"],  // 必ず複数
      "desc": "string",
      "levelNote": "string",
      "levelUp": "string",
      "unlocks": []
    }]
  },
  "statusHistory": [{ "date": "YYYY-MM-DD", "stat": "statKey", "delta": 0, "reason": "string" }],
  "titleHistory": [{ "title": "string", "acquiredAt": "YYYY-MM-DD", "reason": "string" }]
}
```
