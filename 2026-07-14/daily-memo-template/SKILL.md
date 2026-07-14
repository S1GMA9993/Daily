---
name: daily-memo-template
description: Creates today's date directory and dialogue memo file in this Daily repo (S1GMA/Daily), following the repo's standard template (date, theme, "## 対話ログ" heading). Trigger at the start of a new day's dialogue session once the day's theme has been decided, when no memo file exists yet for today's date. Keywords - 今日のテーマ, 対話開始, メモファイル作成, 日付ディレクトリ.
allowed-tools: Bash, Write
---

Today's date: !`date +%F`

## What this skill does

Sets up the current day's working directory in this repo, matching the convention used since 2026-07-07:

```
<YYYY-MM-DD>/
  <theme-slug>.md
```

## Steps

1. Use the injected date above (`YYYY-MM-DD`) — do not re-derive it another way.
2. Check whether `<YYYY-MM-DD>/` already exists. If it does, do not overwrite anything inside it; ask the user before touching existing files.
3. Turn the day's theme (given by the user in the conversation) into a short, descriptive, kebab-case English filename, e.g. "Skillsの使い方" → `claude-code-skills.md`. Do not reuse a generic name like `memo.md`.
4. Create `<YYYY-MM-DD>/<theme-slug>.md` with exactly this header:

   ```markdown
   # <日本語のテーマ見出し>

   日付: <YYYY-MM-DD>
   テーマ: <テーマの一文説明>

   ## 対話ログ
   ```

5. Do not write anything under `## 対話ログ` yet — that section is filled in incrementally during the conversation, one exchange at a time, per this repo's CLAUDE.md.
6. Report back in Japanese which file was created, in one short sentence.
