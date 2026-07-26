# common structure

- 原則として co-location とする
- 原則として1ファイル1エクスポート

## ネームケース

- component: UpperCamelCase
- constant: SCREAMING_SNAKE_CASE
- function: camelCase
- type(schema の型エイリアスを含む): UpperCamelCase
- variable(schema 変数 = zod スキーマ等の値を含む): camelCase

具体的なディレクトリ構成(app 配下の扱い、component のカテゴリ分け、モノレポの workspace 構成など)はプロジェクトごとの技術スタックに強く依存するため、各プロジェクトの `.claude/rules/` 側で定義する。
