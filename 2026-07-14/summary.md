# まとめ：Claude Code Skills / サブエージェント

日付: 2026-07-14
テーマ: Claude Codeをはじめとする生成AIツールの上手な使い方（今回はSkillsとサブエージェントに絞って深掘り）

## Skillsとは

- `SKILL.md`（YAML frontmatter + Markdown本文）で定義する再利用可能な手順書
- `/skill-name`で手動呼び出し、または会話の文脈からClaudeが自動判断して呼び出す
- 最大の特徴：**オンデマンドロード**。呼ばれるまで本文はコンテキストに乗らない
- CLAUDE.md（常時ロードされる知識・規約）とは対照的な位置づけ

## Skillsを"Skills"たらしめているもの

- 本文（手順の中身）の書き方には制限がない＝実質「再利用可能なプロンプト」
- しかしSkillsを特別にしているのは中身の自由度ではなく、**frontmatterのdescriptionによる自動発見の仕組み**と、**呼ばれるまでロードされないオンデマンド性**というシステム側の設計
- 正確には「LLMが能動的に検索している」のではなく、「常時見えている軽量な目次（description一覧）とその場の文脈をパターンマッチし、該当すれば本文を展開する」という仕組み
- 記述言語（英語 vs 日本語）に公式な推奨はなし。フォーマット制限なし、効果的であれば言語は問わない

## 上手に使うベストプラクティス

1. descriptionを明確に、トリガーワードを含める
2. frontmatterで挙動制御（`allowed-tools`、`disable-model-invocation`、`user-invocable`、`paths`など）
3. 動的コンテキスト注入（例: `` !`date +%F` ``で実行時情報を埋め込む）
4. 付随ファイル（reference.md等）へ資料を分離してモジュール化（ただしシンプルな手順は無理に分割しない）
5. 大きいタスクは`context: fork`でサブエージェントに委譲

## 実践：daily-memo-templateスキルを作成

- このDailyリポジトリの「対話開始時に日付ディレクトリ＋メモファイルを自動生成する」運用ルールをSkill化
- 配置: `2026-07-14/daily-memo-template/SKILL.md`（お試し。本採用時は`.claude/skills/`へ移動予定）
- 上記ベストプラクティス（明確なdescription、`allowed-tools`制限、動的コンテキスト注入）を実際に適用
- 未解決の論点: 自動呼び出し（`disable-model-invocation`なし）のままにするか、手動専用にするかは保留中

## サブエージェントとは

- メインの会話とは独立した**別のコンテキストウィンドウ**を持つ実行体
- 「並列処理のための仕組み」という理解は不十分。本質は**コンテキストの分離・節約**
  1. 大量の中間生成物（検索結果・ログ等）を隔離し、メイン会話には要約だけ返す
  2. エージェント種別ごとにツールアクセスを制限できる（例: `Explore`は読み取り専用）
  3. 特定の役割・モデル・ツールセットに特化させられる（`claude-code-guide`、`Plan`など）
- 2種類: **fork**（今の会話の文脈を引き継いで分岐、キャッシュ共有で安い）／**fresh agent**（文脈ゼロから開始）
- 組み込みエージェント（`Explore`、`Plan`、`claude-code-guide`等）とユーザー定義（`.claude/agents/*.md`）の両方が存在

## Skills と サブエージェントの違い（核心）

|  | Skill | サブエージェント |
|---|---|---|
| 正体 | 指示書（Markdown） | 独立した実行体（別コンテキスト） |
| 実行場所 | 呼び出し元と同じ会話の中 | 別の会話、終了後は要約のみ返る |
| コンテキストへの影響 | 本文がそのまま残り続ける | 中間生成物は隔離される |
| モデル・ツール | 呼び出し元と同じ | 別モデル・制限ツールを設定可能 |

判断基準: 「このタスクの中間生成物を今の会話に残したくないか？」→ Yesならサブエージェント、No（手順・知識を思い出したいだけ）ならSkillで十分。両者は`context: fork`で組み合わせ可能。

## 参考リンク

- https://code.claude.com/docs/en/skills.md
- https://code.claude.com/docs/en/memory.md
- https://code.claude.com/docs/en/sub-agents.md
- https://agentskills.io / https://agentskills.io/specification
- https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills
- https://qiita.com/i-inose/items/14f212258dc350857a94
- https://zenn.dev/acntechjp/articles/cca42cc003d125
- https://tech-lab.sios.jp/archives/50570
- https://blog.serverworks.co.jp/claude-code-skills-tips
- https://www.freecodecamp.org/news/how-to-build-your-own-claude-code-skill/
- https://medium.com/realworld-ai-use-cases/the-complete-guide-to-claude-codes-newest-feature-skills-04bdfc26f365

## 次回以降の候補（未消化）

- `daily-memo-template`スキルを`.claude/skills/`に本採用するか、自動/手動どちらの起動にするか決める
- MCPについてもう少し深掘り（Skills/サブエージェントとの3者比較）
