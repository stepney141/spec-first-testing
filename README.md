# spec-first-testing

`spec-first-testing`は、仕様、契約、および観測可能な振る舞いを根拠にテストを設計、実装、委任、およびレビューするための汎用規約兼エージェントスキル（[Agent Skills](https://agentskills.io)形式）である。
現在の実装から逆算して作る同義反復のテストを防ぐことを目的とする。

## 基本原則

- 期待値の根拠は仕様、公開契約、利用者向け文書、および確認済みの不具合事例に置き、現在の実装の出力や内部構造を正しさの証拠にしない。
- テストを書く範囲を明確な観点で判定し、プロセス内で完結する手前の検証の層（前の層）から順に検討し、確かめたい判断を含む処理の段へ直接入力を与えて検査する。
- 自分が制御し外部から観測されない依存（managed）は実物を使い、外部から観測される依存（unmanaged）だけを代替物に差し替えて送信契約を検証する。
- 固定時間の待機や共有状態を避けて決定性を保つ。
- 不具合修正の回帰テストは修正を外して失敗することを確かめ、実装の意味を変える変異（mutation）で検出力を点検する。

対象リポジトリに固有のテスト手引き（検証の層、専用ハーネス、マージ前の検査コマンドなど）がある場合は本スキルと併読し、食い違う箇所はリポジトリ側の規約を優先する。

## 文書一覧

テストの作成やレビュー時の手順と判断規則は[SKILL.md](SKILL.md)に、原則の背景と出典は`references/`に置く。

| 文書 | 定める内容 |
|---|---|
| [SKILL.md](SKILL.md) | 期待値の根拠の優先順、テストを書く範囲と検証の層および検査する段の選び方、振る舞いの表の作成、依存の使い分け、決定性の維持、性質と変異による検出力確認、および実装委任時の独立性 |
| [references/general-principles.md](references/general-principles.md) | 良いテストの5条件の理由、managed / unmanaged 依存の根拠、後の層を足す4類型、不安定なテストを防ぐ対策の一覧、性能やデータや契約および大規模化の原則、ならびに参考資料一覧 |

## エージェントスキルとしての導入

`~/.agents/skills/`を読み込むツール（omp、Codexなど）向けのグローバルスキルとして導入すると、すべてのリポジトリから参照できる。
Claude CodeやAntigravity（`agy`）でも使う場合は、それぞれのグローバルスキルディレクトリへシンボリックリンクを作成する。

```console
git clone https://github.com/stepney141/spec-first-testing.git ~/.agents/skills/spec-first-testing

# Claude Code でも使う場合（~/.claude/skills がなければ事前に作成する）
ln -s ../../.agents/skills/spec-first-testing ~/.claude/skills/spec-first-testing

# Antigravity（agy）でも使う場合（~/.gemini/config/skills がなければ事前に作成する）
ln -s ../../../.agents/skills/spec-first-testing ~/.gemini/config/skills/spec-first-testing
```
