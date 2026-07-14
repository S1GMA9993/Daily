# AIコーディングツール（Claude Codeなど）の上手な使い方

日付: 2026-07-14
テーマ: Claude Codeをはじめとする生成AIツールの効果的な活用方法

## 対話ログ

### Skillsとは何か・上手な使い方

**概要**
- SKILL.md（YAML frontmatter + Markdown）で定義する再利用可能なワークフロー
- `/skill-name` で手動呼び出し、またはClaudeが文脈から自動判断して呼び出す
- 最大の特徴は「オンデマンドロード」：呼ばれるまでコンテキストに乗らないため、スキルを多数保有してもトークンコストはほぼゼロ
- ディレクトリ構成: `SKILL.md`（必須）+ `scripts/` / `examples/` / `references/`（任意）

**他機能との使い分け**
- CLAUDE.md: 常時ロードされる「事実・知識」（規約、ビルド手順など）
- Skills: 呼ばれた時だけロードされる「手順・ワークフロー」
- サブエージェント: 大規模タスクを隔離コンテキストで実行（委譲時のみ）
- MCP: 外部データソース接続
- プラグイン: Skill+エージェント+フック+MCPをまとめて配布する単位
- 大まかに「CLAUDE.md＝知識、Skills＝手順」という棲み分け

**上手に使うコツ**
1. descriptionを明確に書く（Claudeが使用判断する材料になるため、トリガーワードを含める）
2. frontmatterで挙動制御
   - `disable-model-invocation: true` → 手動呼び出し専用
   - `user-invocable: false` → Claude内部専用（背景知識扱い）
   - `allowed-tools` → 事前承認ツールを絞る
   - `paths` → 特定ファイルパターン時のみロード
3. 動的コンテキスト注入（例: `` !`git diff` `` で最新状態を埋め込む）
4. 付随ファイル（reference.md, examples.md等）に資料を分離してモジュール化
5. 大きいタスクは `context: fork` でサブエージェントに委譲しコンテキストを汚さない

**補足**
- Claude Code の Skills は Anthropic 策定の「Agent Skills標準」に準拠しており、Cursor・GitHub Copilot・OpenHands など40+のAIツールで相互利用可能な形式になっている

**参考URL**
- https://code.claude.com/docs/en/skills.md — 公式メインドキュメント
- https://code.claude.com/docs/en/memory.md — CLAUDE.mdとの使い分け
- https://code.claude.com/docs/en/sub-agents.md — サブエージェント詳細
- https://agentskills.io — Agent Skills標準
- https://agentskills.io/skill-creation/evaluating-skills — スキルの評価・改善方法

### 噛み砕いた解説記事（公式ブログ・ブログ記事）

**公式ブログ**
- https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills — Anthropic社内で運用している「9つのSkillsパターン」の解説（2026年6月）

**日本語記事**
- https://qiita.com/i-inose/items/14f212258dc350857a94 — 【Claude Code入門】Skills 徹底解説（初心者向け）
- https://tech-lab.sios.jp/archives/50570 — Claude Code Skillsの使い方と汎用テンプレート公開
- https://blog.serverworks.co.jp/claude-code-skills-tips — Claude Code Skill を効かせる9つのコツ
- https://zenn.dev/acntechjp/articles/cca42cc003d125 — Claude Code Skills 入門ガイド（公式ドキュメントを7ステップで整理）

**英語記事**
- https://www.freecodecamp.org/news/how-to-build-your-own-claude-code-skill/ — commit-message-writerを題材にしたステップバイステップ
- https://medium.com/realworld-ai-use-cases/the-complete-guide-to-claude-codes-newest-feature-skills-04bdfc26f365 — 包括的な実践ガイド

### 実践：ベストプラクティスに沿ってSkillを1つ作ってみた

**題材**: このDailyリポジトリの運用ルール（対話開始時に日付ディレクトリ＋メモファイルを自動生成する）をSkill化する
**配置場所**: `2026-07-14/daily-memo-template/SKILL.md`（お試し用。本採用時は`.claude/skills/`に移動する想定）

**ベストプラクティスの適用箇所**

| ベストプラクティス | 適用内容 |
|---|---|
| descriptionを明確に、トリガーワードを含める | 「いつ使うか」を具体的に記述し、「今日のテーマ」「対話開始」等のキーワードを明記 |
| frontmatterで挙動制御 | `allowed-tools: Bash, Write` で使用ツールを必要最小限に絞る |
| 動的コンテキスト注入 | `` !`date +%F` `` を本文に埋め込み、実行時の日付をClaudeに推測させず正確に渡す |
| 付随ファイルの分離 | 今回は手順がシンプルなので分離せず1ファイルに集約（過剰な分割を避けた） |

**中身の要点**: 今日の日付ディレクトリを作る → テーマ名からkebab-caseの英語ファイル名を決める → テンプレートのヘッダー（日付・テーマ・`## 対話ログ`見出し）だけ書き込み、対話ログ本文自体は書かない（本文は会話の途中で逐次追記する運用ルールのため）。

**未解決の論点**: `disable-model-invocation`を指定していないため、Claudeが文脈から自動で呼び出すことも`/daily-memo-template`で手動呼び出すこともできる状態。運用ルール上は自動呼び出しが自然そうだが、最終判断は保留中。

### SKILL.mdは英語で書くべきか

- 公式ドキュメント・Agent Skills標準仕様・engineering blogのいずれにも「英語で書くべき」という明示的な推奨は**なし**
- Agent Skills仕様の記載: 「フォーマット制限はなく、エージェントが効果的にタスクを遂行できるものを書けばよい」（言語不問）
- ネット上のサンプルが英語ばかりなのは慣例であり、必然ではない。日本語のSKILL.mdも実際に公開されている
- 個人ルール（`~/.claude/CLAUDE.md`の「Code: English only」）はソースコードの命名規則が主眼で、SKILL.md（Claudeへの指示書）に厳密適用すべきかは判断の余地あり
- 実務上の落としどころ：descriptionはどちらの言語でも自動ルーティングは機能する／本文はチーム共有の有無や自分が書きやすい言語で選べばよい
- 参考: https://agentskills.io/specification, https://code.claude.com/docs/en/skills

### Skillsを"Skills"たらしめているものは何か

「本文の書き方に型がない＝プロンプトを再利用可能な手順書としてまとめただけ」という理解は半分正解、半分不足。2層に分けて整理：

1. **必須の型（Skillsたらしめる部分）**: `SKILL.md`というファイル名＋ディレクトリでのpackaging、frontmatterに最低限`name`と`description`が必要。この`description`をClaudeが常時スキャンし、会話文脈と照合して読み込むか判断する（＝自動発見の仕組み）
2. **自由な部分**: frontmatter以降のMarkdown本文（手順書の中身）は書き方・言語・構成が完全に自由（「no format restrictions」はここの話）

結論: 中身が自由なプロンプトである点だけを見ると「型がない」ように見えるが、Skillsを特別にしているのは中身の自由度ではなく、**description による自動発見・ルーティング**と**呼ばれるまでコンテキストに乗らないオンデマンドロード**というシステム側の仕組み。CLAUDE.mdに同じ手順を書いても機能はするが、常時ロードされる点とdescriptionベースの自動判断がない点で別物になる。

**補足の精緻化**: 「description登録→LLMが自動検索」という理解は概ね正しいが、正確には「検索」というよりは「常時見えている目次（description一覧）とその場の文脈をLLMがパターンマッチし、該当すれば本文をオンデマンド展開する」という方が実態に近い。descriptionは毎回能動的に検索されるのではなく、常にコンテキストに軽量な形で載っている（今回の会話でもSkills一覧としてdescription付きで常時見えている）。CLAUDE.mdは本文ごと常時ロード、Skillsは目次だけ常時ロードして本文は必要時のみ、というのがコンテキスト効率設計の核。

### サブエージェントとは何か（並行処理はおまけ）

「並列処理のための仕組み」という理解は不十分。本質は**メインの会話とは独立したコンテキストウィンドウを持つエージェントを立ち上げること**＝コンテキストの分離・節約が主目的。

**並列処理だけではない理由**
1. **コンテキスト汚染の防止**: 大量のツール出力（検索結果・ログ・ファイル中身）を読む作業をサブエージェントに任せると、生の出力はサブエージェント側に留まり、メイン会話には要約結果だけが返る（実例: 今日のSkills調査でWebSearchの生データはこのメモ作成者〔メイン会話〕には入っていない）
2. **ツールアクセス制限によるリスク低減**: エージェント種別ごとに使えるツールが異なる（例: `Explore`は読み取り専用でEdit/Writeを持たない）
3. **専門性の付与**: `claude-code-guide`（Claude Code自体の質問に強い）、`Plan`（設計特化）など役割・ツールセットを絞ったエージェントを使い分けられる

**2種類ある**
- **fork**: 今の会話の文脈をまるごと引き継いで分岐。キャッシュも共有するので安い。「経緯を知った上で一部だけ別スレッドでやらせたい」時に使う
- **fresh agent**: 文脈ゼロから開始。独立した新規タスクを渡す時に使う

参考: https://code.claude.com/docs/en/sub-agents.md

### サブエージェントは定義済み？ユーザー定義可能？

両方。
- **組み込み**: `claude-code-guide`、`Explore`（読み取り専用の高速検索）、`Plan`（設計特化）、`general-purpose`（汎用）などが最初から用意されている
- **ユーザー定義**: `.claude/agents/*.md` にfrontmatter（名前・description・使用モデル・ツール制限・reasoning effortなど）を書くことで、自分専用のサブエージェントを追加できる。プラグイン配布時もこの定義ファイルが一緒にバンドルされる

Skillsとの違いのイメージ: Skillsは「手順書（タスクの型）」、サブエージェントは「その手順を実行する専属の作業者（役割・ツール権限・モデルまでセットになった人格）」。

### サブエージェント vs Skills の違い（核心：コンテキスト分離の有無）

|  | Skill | サブエージェント |
|---|---|---|
| 正体 | 指示書（Markdown） | 独立した実行体（別のコンテキストウィンドウ） |
| 実行される場所 | 呼び出した側と同じ会話の中 | 別の会話として実行、終わったら要約だけ返る |
| コンテキストへの影響 | 本文がそのまま今の会話に読み込まれ残り続ける | 内部の試行錯誤は隔離され、呼び出し元は汚れない |
| モデル・ツール | 呼び出した側と同じ | 別モデル（Haiku等）や制限ツールを設定可能 |

**判断基準**: 「このタスクの過程で出る大量の中間生成物を、今の会話に残したくないか？」→ Yesならサブエージェント、No（手順・知識を思い出したいだけ）ならSkillで十分。

**実例**: 今日のSkills調査はサブエージェント（`claude-code-guide`）に委譲したため、WebSearchの生データはこの会話に入っていない。もしSkillとして自分でやっていたら、検索の生データが全部この会話に流れ込んでいたはず。

**補足**: Skillのfrontmatterで`context: fork`を指定すると「このSkillをサブエージェント(fork)として実行する」という組み合わせも可能（両者は排他ではない）。

