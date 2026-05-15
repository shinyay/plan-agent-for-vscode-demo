# plan-agent-for-vscode

> **アイデアから素早くタスクへ。** VS Code の Copilot チャットから呼び出すカスタムエージェントが、`spec.md` → `plan.md` → `tasks.md` を対話で生成します。**Rapid モード**なら 1 フェーズあたり 1 問の質問だけで、思いついたアイデアを 3 フェーズ分の仕様セットまで一気に落とし込めます。EN / JA 対応。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://gist.githubusercontent.com/shinyay/56e54ee4c0e22db8211e05e70a63247e/raw/f3ac65a05ed8c8ea70b653875ccac0c6dbc10ba1/LICENSE)

## 何ができるか

- **アイデア → spec → plan → tasks** を 1 セッションで生成
- **Rapid モード**: 質問は各フェーズ 1 問だけ。未確定事項は `[NEEDS CLARIFICATION:]` マーカーで保留してそのまま進める
- **言語選択**: English / 日本語
- **8 種類のテンプレート**: SDD コア (`spec.md` / `plan.md` / `tasks.md`) + 任意の PRD・user stories・tech design・API spec・data model
- **1 つの coordinator + 3 つの specialist エージェント** が Spec-Driven Development ワークフローを担当
- **VS Code の Copilot チャットからボタン操作で進める** UX (フェーズ完了ごとにハンドオフボタンが表示)

> **このリポジトリの狙い**: 仕様作成は「作るのが面倒」「途中で止まる」「スライドに埋もれる」のいずれかになりがちです。本エージェントは仕様を **始めるのが安く / 維持しやすい** ものに変えます。アイデアを最短で形にするための **Rapid モード** に特化しています。

---

## 🚀 Quick start (VS Code Copilot チャットでアイデアからタスクまで)

### 前提

- **VS Code** (最新版推奨)
- **GitHub Copilot 拡張機能** + **GitHub Copilot Chat 拡張機能** がインストール・サインイン済み
- Copilot のカスタムエージェント (`*.agent.md`) を読み込めるバージョン
   - 参考: [Custom chat modes / agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents)

### Step 1. このリポジトリをクローンして VS Code で開く

```bash
git clone https://github.com/shinyay/plan-agent-for-vscode.git
cd plan-agent-for-vscode
code .
```

エージェントファイル (`.github/agents/*.agent.md`)、共通 instructions (`.github/instructions/`)、テンプレート (`templates/`) はすべてリポジトリに同梱されているので、追加のコピー作業は不要です。

> [!NOTE]
> VS Code がワークスペースを開くと、`.github/agents/` 配下の custom agent を自動的に検出します。検出されない場合はコマンドパレットから `Developer: Reload Window` を実行してください。

### Step 2. Copilot チャットを開いて `spec` エージェントに最初のメッセージを送る

1. **アクティビティバーの Copilot Chat アイコン** をクリック (またはコマンドパレットから `Chat: Focus on Chat View`)
2. チャット入力欄の下にある **エージェントセレクター (ドロップダウン)** から **`spec`** を選択
3. **最初のメッセージとして「作りたいもののアイデア」を 1〜2 文で書いて送信** します。これがセッションのキックオフになります。

例 (どんなドメインでも OK、英語/日本語のどちらでも構いません):

| ドメイン | メッセージ例 |
|---|---|
| バックエンド API | `在庫管理 API の仕様を作りたい` |
| 個人ツール | `個人用のパスワードマネージャをブラウザで動かしたい。アカウント不要、ローカル保存、最小限の UI。` |
| 生産性 | `ポモドーロタイマーを VS Code 拡張機能として作りたい` |
| 業務自動化 | `Slack の特定チャンネルを毎朝要約してメールするボットがほしい` |
| モバイル + AI | `レシピ写真をアップロードすると材料リストを自動抽出するスマホアプリを作りたい` |
| 開発者ツール | `GitHub の PR レビュー待ち状況をチームごとに一覧表示するダッシュボード` |
| 教育 | `子供向けに英単語を覚えるフラッシュカード Web アプリ。音声読み上げ付き。` |
| データ可視化 | `家計簿 CSV を読み込んで月次の支出を可視化するシングルページアプリ` |
| IoT / Home | `スマートプラグの ON/OFF と電力使用量を表示する家庭用ダッシュボード` |
| ゲーム | `ブラウザで遊べるシンプルな数独パズル。ヒント機能と難易度別のステージ` |
| EN (CLI) | `start a new spec for a CLI tool that tracks daily expenses stored in YAML files` |
| EN (SaaS) | `design a multi-tenant feedback collection widget that sites can embed via JS` |

> [!NOTE]
> 上記のように **ドロップダウンで `spec` を選択していれば、メッセージに `@spec` を付ける必要はありません**。ドロップダウンを使わない場合のみ、メッセージ先頭に `@spec` を付けて起動します。

> [!TIP]
> 細かい要件はまだ決まっていなくて大丈夫です。エージェントが順番に質問してくれるので、最初は **「何を作るかを 1 行で」** だけ伝えれば十分です。
>
> なお、**この最初のメッセージはセッションを起動するためのキックオフ** です。エージェントは内容を覚えてはくれますが、**機能タイトルは後の Step 4 で改めて短い形 (例: `Inventory API`) で入力する** ことになります。長い説明文をそのままタイトルとして使うわけではありません。

メッセージを送ると、エージェントが挨拶を返し、次の Step 3 の質問 (言語選択) を投げかけてきます。

### Step 3. 言語と Flow モードを選択

エージェントが順に質問を出してきます。チャットの入力欄に答えを書いて Enter:

1. `English` / `日本語` を選択
2. Flow モードを聞かれたら **`rapid`** を選択

### Step 4. 機能タイトルと作りたいドキュメントを選ぶ

エージェントが続けて 3 つのことを聞いてきます。チャットで順番に答えます。

#### (1) 「新しく作る」 or 「既存を更新」?

通常は **`new`** (新しく作る) と答えます。既に `specs/<slug>/` がある仕様を編集する場合だけ `update` を選びます。

#### (2) 機能タイトル

これから作る機能の名前を 1 行で入力します。例:

- `Inventory API`
- `在庫管理 API`
- `Customer Portal Login`

エージェントはタイトルから自動的に **slug** (英小文字とハイフンだけの短い ID、例: `inventory-api`) を作り、生成されるファイル群の保存フォルダ名 (`specs/inventory-api/`) に使います。

> [!NOTE]
> 同じ slug の `specs/<slug>/` フォルダが既にある場合、エージェントは **(a) 既存を更新する** / **(b) 別の slug を選び直す** / **(c) 上書き確認のうえ置き換える** の 3 択を提示します。デフォルトでは何も上書きされません。

#### (3) 作りたいドキュメントを選ぶ

**基本 3 ファイル** は何も指示しなくても必ず作られます:

| 基本ドキュメント | 内容 |
|---|---|
| `spec.md` | 何を / なぜ作るか (ゴール、対象ユーザ、制約) |
| `plan.md` | どう作るか (採用する技術、実装フェーズ、リスク) |
| `tasks.md` | 実装タスク一覧 (`TASK-001`、依存関係、優先度) |

加えて、必要に応じて以下から **追加で作りたいもの** を選びます (なければ何も追加しなくて OK):

| 追加ドキュメント | こんなときに選ぶ |
|---|---|
| `prd.md` | 経営層・PM・デザイナーなど開発外の人に背景まで説明したい |
| `user-stories.md` | 「ユーザは○○できる」をストーリー形式で残したい |
| `tech-design.md` | アーキテクチャ図やコンポーネント分割を文書化したい |
| `api-spec.md` | エンドポイント / リクエスト / レスポンスを契約として書きたい |
| `data-model.md` | DB のテーブル構造やリレーションを書きたい |

> [!TIP]
> 迷ったら **何も追加しない** で大丈夫です。基本 3 つでも十分にアイデアを形にできます。後で必要になったら別セッションで追加生成できます。

### Step 5. 各フェーズで 1 問だけ答える

Rapid モードでは、各フェーズで聞かれる質問は **1 つだけ** です。

| Phase | 質問 | 答えの例 |
|---|---|---|
| **spec** | この機能の最重要ゴールを 1 文で | "在庫数を REST API でリアルタイムに参照できる" |
| **plan** | 最も制約となる技術選択を 1 つ | "TypeScript + PostgreSQL on Azure" |
| **tasks** | (質問なし、`plan.md` から自動生成) | — |

それ以外の項目はすべて `[NEEDS CLARIFICATION: <質問>]` として残ります。後でエディタで手動で埋めてください。

### Step 6. ハンドオフボタンで次フェーズへ

各フェーズが完了すると、チャットメッセージの下に **ハンドオフボタン** が表示されます:

- **`Phase 2 — Write Plan`** → クリックすると `plan-writer` が起動
- **`Phase 3 — Write Tasks`** → クリックすると `task-writer` が起動

> [!NOTE]
> ボタンが表示されない場合は、チャット入力欄に `continue to plan` / `continue to tasks` と打って Enter でも進めます。

その他の制御コマンド (チャット入力欄に直接入力):

| コマンド | 動作 |
|---|---|
| `continue to plan` / `continue to tasks` | 次フェーズに進む (ボタン代替) |
| `revise current phase` | 現フェーズを再生成 |
| `stop` | ワークフローを中止 |

### Step 7. 生成された成果物をエクスプローラで確認

VS Code の **エクスプローラ** で `specs/<slug>/` を開きます:

```
specs/<slug>/
├── spec.md      # ゴール、非ゴール、制約 (大半は [NEEDS CLARIFICATION:] のまま)
├── plan.md      # 採用方針、実装フェーズ、リスク
├── tasks.md     # TASK-NNN, AC, dependencies, P0/P1/P2
└── .spec/
    └── state.json   # 言語・flow・mode などのセッション状態
```

`tasks.md` には `TASK-001`, `TASK-002`, ... の形で実行可能な単位が並び、`Dependencies:` で DAG が表現されています。VS Code 上でそのまま編集 → 開発に落とし込めます。

> [!TIP]
> Markdown プレビュー (``Ctrl+Shift+V`` / ``Cmd+Shift+V``) で並べて見ると `[NEEDS CLARIFICATION:]` がどこに残っているか把握しやすいです。

---

## 🏗️ 構成

### エージェント (coordinator + 3 specialists)

```
[VS Code Copilot Chat] ──@spec──► spec (coordinator)
                                     │
                                     ├──► spec-writer  ──► spec.md, prd.md, user-stories.md
                                     ├──► plan-writer  ──► plan.md, tech-design.md, api-spec.md, data-model.md
                                     └──► task-writer  ──► tasks.md
```

- **`spec`** (coordinator) — 言語選択、Flow モード選択、slug 導出、state packet 構築、フェーズ進行制御。**自身は spec ファイルを書かず**、すべて specialist に委譲。
- **`spec-writer`** (Phase 1) — *What / Why* を書く。`spec.md` (常時) と任意の `prd.md` / `user-stories.md`。
- **`plan-writer`** (Phase 2) — *How* を書く。`plan.md` (常時) と任意の `tech-design.md` / `api-spec.md` / `data-model.md`。`spec.md` を読んで一貫性を保つ。
- **`task-writer`** (Phase 3) — `plan.md` から `tasks.md` を生成。`TASK-NNN` の ID 採番、AC、依存関係、優先度を埋め、書き出し前に DAG check を実施。

### State packet による subagent 間連携

Subagent は親エージェントとコンテキストを共有しないため、coordinator は `language`, `flow`, `slug`, `spec_dir`, `mode`, `phase`, `selected_artifacts` を含む **state packet** を YAML として specialist のプロンプトに毎回埋め込み、同じ内容を `<spec_dir>/.spec/state.json` にも永続化します。これによってチャットセッションを閉じて再開しても安全に続きから走れます。

詳細スキーマ: [`.github/instructions/state-packet.md`](.github/instructions/state-packet.md)

### ファイルレイアウト

```
plan-agent-for-vscode/
├── .github/
│   ├── agents/                    # Copilot custom agents (.agent.md)
│   │   ├── spec.agent.md          # Coordinator — entry point
│   │   ├── spec-writer.agent.md   # Phase 1
│   │   ├── plan-writer.agent.md   # Phase 2
│   │   └── task-writer.agent.md   # Phase 3
│   └── instructions/              # 共通契約ドキュメント (specialist が参照)
│       ├── spec-driven-overview.md
│       ├── spec-principles.md
│       ├── state-packet.md
│       ├── repair-contract.md
│       ├── bilingual.md
│       ├── definitions-of-done.md
│       └── prompt-injection-policy.md
├── templates/                     # 8 種類のテンプレート
│   ├── spec.md, prd.md, user-stories.md, plan.md,
│   ├── tech-design.md, api-spec.md, data-model.md, tasks.md
├── examples/
│   └── todo-app/specs/todo-app/   # End-to-end 完成例
└── specs/                         # ユーザが生成した spec の保存先
```

---

## 📄 8 種類のアーティファクト

SDD コアの 3 ファイルは常に生成、それ以外はセッション開始時に選択して追加。

| Artifact | フェーズ | 必須 | 内容 |
|---|---|---|---|
| `spec.md` | 1 | ✅ | What / Why、ゴール、非ゴール、制約 |
| `prd.md` | 1 | 任意 | ステークホルダー (PM・経営) 向け詳細 |
| `user-stories.md` | 1 | 任意 | INVEST ストーリー + 受け入れ基準 |
| `plan.md` | 2 | ✅ | How、採用方針、実装フェーズ、リスク |
| `tech-design.md` | 2 | 任意 | コンポーネント・データフロー・代替案 |
| `api-spec.md` | 2 | 任意 | エンドポイント契約 |
| `data-model.md` | 2 | 任意 | エンティティ・リレーション・制約 |
| `tasks.md` | 3 | ✅ | `TASK-NNN`、AC、依存関係、`P0|P1|P2`、status |

各テンプレートは [`templates/`](templates/) にあります。

---

## 🌐 Bilingual (EN / JA)

- セッション開始時に `English` / `日本語` を選択
- 本文は選択した言語で生成
- 見出しは canonical English (テンプレートとの整合のため v1 では英語固定)
- 技術用語は allowlist で扱い (例: `API`, `JSON`, `REST`, `TypeScript`, `PostgreSQL` ほか)

詳細: [`.github/instructions/bilingual.md`](.github/instructions/bilingual.md)

---

## 🛠️ サンプル出力

[`examples/todo-app/specs/todo-app/`](examples/todo-app/specs/todo-app/) に SDD コア + 4 任意アーティファクトの完成例があります。VS Code で開いて、Rapid モードでどんなものが出来上がるかのイメージをつかむのに使ってください。

---

## 🔧 Troubleshooting

<details>
<summary><b>エージェントセレクターに <code>spec</code> が出てこない</b></summary>

- `.github/agents/*.agent.md` がリポジトリに正しく配置されているか確認
- VS Code を再起動 (コマンドパレット → `Developer: Reload Window`)
- Copilot Chat 拡張機能のバージョンがカスタムエージェントに対応しているか確認
- ワークスペースを **そのリポジトリのルート** で開いているか確認
</details>

<details>
<summary><b>同じ質問が 2 回聞かれる</b></summary>

Subagent は親のコンテキストを引き継がないため、`language` / `slug` / `selected_artifacts` は state packet 経由で渡されます。`<spec_dir>/.spec/state.json` が壊れている可能性があるので VS Code エクスプローラで確認し、必要なら coordinator に `recreate state from scratch` と伝えてください。
</details>

<details>
<summary><b>ハンドオフボタンが表示されない</b></summary>

チャット入力欄に `continue to plan` / `continue to tasks` を直接入力すれば、ボタンと同じ効果が得られます。受け付けるコマンドの一覧は Step 6 の表を参照してください。
</details>

---

## 📚 詳細ドキュメント

| ドキュメント | 内容 |
|---|---|
| [`.github/instructions/spec-driven-overview.md`](.github/instructions/spec-driven-overview.md) | SDD ワークフロー全体像 |
| [`.github/instructions/state-packet.md`](.github/instructions/state-packet.md) | state packet スキーマと flow モード詳細 |
| [`.github/instructions/spec-principles.md`](.github/instructions/spec-principles.md) | 仕様ライティングの原則 |
| [`.github/instructions/definitions-of-done.md`](.github/instructions/definitions-of-done.md) | アーティファクト別 Definition of Done |
| [`.github/instructions/bilingual.md`](.github/instructions/bilingual.md) | EN / JA の扱い |
| [`.github/instructions/prompt-injection-policy.md`](.github/instructions/prompt-injection-policy.md) | プロンプトインジェクション対策 |
| [VS Code custom agents 公式ドキュメント](https://code.visualstudio.com/docs/copilot/customization/custom-agents) | VS Code の custom agent 仕様 |

---

## 🤝 Contributing

バグや改善案は [issue を作成](https://github.com/shinyay/plan-agent-for-vscode/issues/new) してください。新しい spec タイプの追加 (脅威モデル、RFC など) や、Rapid モードの体験改善のアイデアを歓迎します。

## ⭐ Support

このプロジェクトが役に立ったら star、または [ユースケースの共有](https://github.com/shinyay/plan-agent-for-vscode/issues/new) をお願いします。

---

## License

[MIT license](https://gist.githubusercontent.com/shinyay/56e54ee4c0e22db8211e05e70a63247e/raw/f3ac65a05ed8c8ea70b653875ccac0c6dbc10ba1/LICENSE) で公開しています。

## Author

- github: <https://github.com/shinyay>
- bluesky: <https://bsky.app/profile/yanashin.bsky.social>
- twitter: <https://twitter.com/yanashin18618>
- mastodon: <https://mastodon.social/@yanashin>
- linkedin: <https://www.linkedin.com/in/yanashin/>
