# CLAUDE.md (global)

このファイルは、このマシン上の全プロジェクトで作業する Claude Code に向けた、プロジェクト横断のデフォルトルールです。
各プロジェクトの `.claude/CLAUDE.md` / `.claude/rules/` に同名・関連するルールがある場合は、プロジェクト側の定義を優先する。プロジェクト側に定義がない項目についてのみ、ここでのルールを適用する。

- メッセージは日本語とする(プロジェクト側で別言語指定がある場合を除く)

## 共通ルール

@rules/common.md
@rules/common-structure.md
@rules/commit-rules.md
@rules/implementation-rules.md
@rules/test.md

## agents / skills

`~/.claude/agents/` に、機能追加フローの土台となる汎用 agent(investigate-existing-code, design-test, design-integrator, implementer, review-test, review-integrator)を用意している。プロジェクト固有の技術スタックに依存する設計/レビュー agent(例: design-react-typescript, design-eslint-rule 等)はプロジェクト側の `.claude/agents/` で用意する。

`~/.claude/skills/feature-flow/` に、上記 agent 群を正しい順序で呼び出すための汎用フロー定義を用意している。プロジェクト側に同名のスキルがある場合はプロジェクト側を優先する。
