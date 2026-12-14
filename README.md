# spec-first-testing

`spec-first-testing`は、仕様、契約、および観測可能な振る舞いを根拠にテストを扱うための汎用規約であり、[Agent Skills](https://agentskills.io)形式のエージェントスキルでもある。
テストの設計、実装、委任、レビュー、および監査を対象とし、現在の実装から期待値を逆算する同義反復のテストと、テストの改変による見かけ上の合格を防ぐことを目的とする。

## 概要

共通の手順と判定規則は[SKILL.md](SKILL.md)にまとめ、理論的背景や個別領域の指針は`references/`の3文書に分けて置いている。

- **期待値の独立性とテスト先行**：期待値は仕様、公開契約、利用者向け文書、および確認済み不具合事例から導き、本番コードの変更より先にテストを書くことを既定とする。
  公開境界の確定度や利用者の指定に応じて、一括具体化と1件ずつの反復具体化（TDD）を選び、段階を刻みながら実装と回帰確認を進める。
  なお、仕様不在の純粋なリファクタリングでは、標識つきの特性化テストを認める。
- **公開境界での検証と品質基準**：非公開の内部構造ではなく公開境界で検証する。
  開発側が完全に制御し外部から観測されない依存（managed）には実物を使う。
  外部から観測される依存（unmanaged）だけをフェイク等の代替物に差し替える。
  あわせて、1テスト1振る舞い、条件分岐に入れない検証文（アサーション）、および環境分離を守ることで、保守性、診断性、決定性を保つ。
- **2段階の検出力確認とテスト保護**：新規テストごとに、検証文の不一致によって失敗することを観測する（Red確認）。
  あわせて、本番コードの主要分岐へ独立した意味変異を加えて検出できるかも確かめる（変異確認）。
  実装を委任する際はハッシュ記録と権限分離によってテストの改変を防ぎ、既存テストの監査では5区分と未検証の欠落一覧に基づいて処置する。

対象リポジトリに固有のテスト手引きがある場合は本スキルと併読し、食い違う箇所はリポジトリ側の規約を優先する。
各参照文書（`references/general-principles.md`、`references/specialized-testing.md`、`references/suite-operations.md`）を読む条件は、[SKILL.md](SKILL.md)冒頭の表にまとめている。

## エージェントスキルとしての導入

`~/.agents/skills/`を読み込むツール（omp、Codexなど）向けのグローバルスキルとして導入すると、すべてのリポジトリから参照できる。
Claude CodeやAntigravity（`agy`）でも使う場合は、それぞれのグローバルスキルディレクトリへシンボリックリンクを作成する。

```console
git clone https://github.com/stepney141/spec-first-testing.git ~/.agents/skills/spec-first-testing

# Claude Code でも使う場合、~/.claude/skills がなければ事前に作成する
ln -s ../../.agents/skills/spec-first-testing ~/.claude/skills/spec-first-testing

# Antigravity（agy）でも使う場合、~/.gemini/config/skills がなければ事前に作成する
ln -s ../../../.agents/skills/spec-first-testing ~/.gemini/config/skills/spec-first-testing
```
