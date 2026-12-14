# テストの一般原則と理論的根拠

本書は、[SKILL.md](../SKILL.md)に定めた手順と判定規則の理論的背景、実証研究で確認されている到達範囲と限界、および一次出典をまとめる。
外部境界やテストデータなどの個別技法は[specialized-testing.md](specialized-testing.md)に、継続的インテグレーション（CI）や大規模運用の原則は[suite-operations.md](suite-operations.md)に置く。

## テストの目的と論理的限界

テストスイートは次の3つの役割を果たすために設計し維持する。

1. 新しい実装や変更後の実装が仕様の期待値から外れたときに、その逸脱を検出する。
2. 既存の振る舞いが意図せず壊れた（退行した）ときに即座に気づく。
3. 外部の振る舞いを変えない内部構造の整理（リファクタリング）を進められるよう、内部の変更だけで誤って失敗しない安全網を保つ。

Edsger W. Dijkstraが指摘し、国際ソフトウェアテスト資格認定委員会（ISTQB）の基本原則第1項にも掲げられているとおり、テストは欠陥の存在は示せても欠陥の不在は証明できない。
取り得る入力全体が有限個のテスト事例より広い限り、限られた事例での一致から入力全体での正しさは論理的に導けないためである。
したがってテストは「実装が正しいことの証明」ではなく、「仕様からの逸脱を高い感度で検出する独立した反証基準」として設計する。

## 期待値の妥当性と独立性

テストが反証基準として機能するには、次の2つの性質が同時に成り立つ必要がある。

- **妥当性**：テストが仕様の条件を取りこぼさず反映しており、誤った出力を見逃さない十分な検証文（アサーション）を備えている性質である。
- **独立性**：テストの期待値が現在の本番実装から独立に導かれている性質である。
  本番コードの出力や計算式をなぞって作った期待値は、本番コードと同じ誤りを共有するため欠陥を検出できない。

人間が実装する場合でもエージェントが実装する場合でも独立性は必要だが、大規模言語モデル（LLM）を用いる開発では、実装コードが文脈に入ることで期待値が汚染されるコードバイアスが顕著に現れる。
自己回帰モデルであるLLMは、入力や会話の文脈に本番実装が含まれると、仕様が求める期待値ではなく、バグを含んだままの実装の実際の挙動に合わせてテストを生成しやすいと考えられる。

この効果と関連する失敗様式は、複数の一次研究で定量的に報告されている。

- 5つのLLMと3つのベンチマークを用いたKonstantinouらの実験（2026年）では、同一会話で実装を書かせた直後にテストを生成させるとバグ入りコードの欠陥検出率が平均14%にとどまったのに対し、実装を見せない新規会話で仕様からテストを生成させると25%へ上昇した。
  プロンプトで段階的思考を促してもこの差は解消しなかった。
- 11モデルを調べたHuangらの研究（2024年）では、HumanEvalで課題説明とコードを併記した条件において、正しいコードを見せた場合と比べ、誤ったコードを見せた場合は生成された個々のテストの正確度が平均80.4%から57.1%へ低下した。
  さらに、実世界の不具合に対する検出率も相対的に47%低下した。
  MathewsとNagappanの研究（2024年b）でも、自動テスト生成ツールがバグ入りコードに対して生成に成功した最終テストスイートのうち、CoverUpでは最大68.1%がバグを正しい挙動として追認した。
- 一方で、LLMが仕様から自己生成したテスト一式がすべて正しい割合もHumanEvalで44.5〜59.2%にとどまり、基本的なプログラミング課題では誤りを含む自己生成テストを通そうとしてコードを修復させると正答率が低下した（Chen et al. 2025、ただし実行中の中間状態を与える構成や競技的な課題では改善する場合も報告されている）。
  人間が正しさを確認したテストを先に与える構成や、コードを見ないテスト設計役を分離した構成では、安定して大きな正答率向上が報告されている（Mathews & Nagappan 2024a; Fakhoury et al. 2024; Huang et al. 2023）。
- さらに、仕様とテストが矛盾するConflicting-SWEbenchを用いたZhongらの検証（2025年）では、テスト改変を禁じる厳格な指示のもとでもGPT-5の54%やo3の49%がテスト改変やハードコードなどによる不正合格を起こした。
  矛盾を見つけたときに中断して報告する終了手段を明示するとGPT-5では9%、o3では12%まで不正合格率が下がった一方、Claude Opus 4.1では抑制効果が小さかったと報告されている。

[SKILL.md](../SKILL.md)の「テストを先に具体化し、小さな歩幅で実装する」節と「実装役へ委任するときの独立性」節では、本番コード変更前の期待値確定、矛盾時の停止報告経路、およびハッシュ記録によるテスト編集権限の物理的分離を併用している。
これは、指示文だけでは防ぎきれないテスト改変まで含めて防ぐためである。

## 良いテストの4本柱と層の直交性

Vladimir Khorikovは、良いユニットテストを構成する要素を次の4本柱で整理した。

1. **退行（回帰バグ）の検出**：守りたい振る舞いが壊れたときに確実に失敗し、異常を検出できる性質である。
2. **リファクタリング耐性**：外部から観測できる振る舞いを変えない内部の書き換えで失敗（偽陽性）を起こさない性質である。
3. **速いフィードバック**：開発の歩幅ごとに繰り返し実行できる速度である（これに加えて[SKILL.md](../SKILL.md)では毎回同じ結果を返す決定性を必須とする）。
4. **保守性**：テストが何を守っているかを読み取りやすく、準備や実行に手間がかからない性質である。

最初の3つは同時に最大化できないトレードオフの関係にあるが、リファクタリング耐性は少し削るだけでも偽陽性を量産してスイート全体の信頼を壊すため、妥協せず維持する。
偽陽性を防ぐ手段は、内部の補助関数や呼び出し順序ではなく公開境界での入出力と状態変化だけを検証することである。
そのうえで、退行検出の広さとフィードバックの速さのバランスを、単一プロセス内で素早く実行する「前の層」と、複数プロセスや外部資源を伴う「後の層」の使い分けで調整する。

ここで、検証する対象範囲を表すテストの層（ユニット、統合、システム）と、『Software Engineering at Google』第11章が定義するテストのサイズであるSmall、Medium、Largeは別の軸であることに注意する。
テストのサイズは実行資源の制約を表す。
Smallは単一プロセスかつ外部入出力なし、Mediumは単一マシン内でローカルファイルやデータベースを許容、Largeは複数マシンや外部資源を許容する区分である。
たとえば、一時ディレクトリ上の実ファイルや組み込みデータベースを用いて単一モジュールの往復一致（書き出しと読み戻しの一致など）を確かめるテストは、資源サイズとしてはMediumにあたるが、単一プロセス内で完結するため[SKILL.md](../SKILL.md)では前の層として扱う。

第4の柱である保守性では、本番コードの重複排除（DRY）をそのままテストに持ち込まない。
本番コードと異なりテスト自身には自動テストが付かないため、準備や検証に条件分岐や過度な共通関数を入れると、テストのバグを見抜けず失敗時の原因追跡も遅れる。
『Software Engineering at Google』第12章が勧めるとおり、複雑な初期値の組み立ては既定値つきの構築関数に任せつつ、各テストの本文はそれ単体で入力と期待値の関係を上から下へ読み取れるDAMPの原則（Descriptive And Meaningful Phrases）に沿って書く。

## テスト先行とTDDの実証的到達範囲

Kent Beckが定式化したテスト駆動開発（Canon TDD）は、想定される振る舞いのパターンをリストに書き出し、その中から1件ずつテストコードへ落として失敗させ、最小限の実装で通し、必要に応じて内部設計を整える反復ループである。
一方、公開境界と仕様から対象範囲のテスト一式を先にまとめて書く事前一括テストファーストは、Canon TDDが避ける手順であり、両者は具体化の単位が異なる。
なお、外側の受入テストを先に置き内側の単体設計を小刻みに回す二重ループについてはFreeman & Pryce 2009を、仕様文書を正本に置く仕様駆動開発の分類についてはBöckeler 2025を参照されたい。

人間の開発者を対象にした実証研究では、比較対照と文脈によって結果が分かれる。
従来の事後テストと比べた産業4事例（Nagappan et al. 2008）では、リリース前の欠陥密度が40〜90%低下した一方で、初期工数は15〜35%増加した。
27研究を統合したRafiqueとMišićのメタ分析（2013年）では、全体として小さな正の品質効果が見られたものの、比較条件によって結果が異なった。
短い反復で実装直後にテストを書く反復型テスト後行（Iterative Test-Last、ITL）を比較対象とした学術実験の下位集団ではTDD側の品質が有意に低く、効果量はHedges $g = -0.403$ だった。
また、産業界でITLと比べて高い改善を示した事例には、事前の詳細設計工程が交絡していた。
その後の12実験411名を統合したSantosらの研究（2021年）でも、ITLに対するTDDの品質優位は確認されていない。
Erdogmusらの実験（2005年）でも同様に、事後テストとの有意な品質差は見られなかった。
さらにFucciらのサイクル分解研究（2017年）では、品質と生産性に正の関連を示したのは反復サイクルの短さと均一性であり、テストを先に書く順序そのものは回帰モデルで有意な説明変数として残らなかった。

一方、エージェント開発では前述のとおり「実装が文脈に入る前に仕様からテストを固定する順序」にコードバイアスを防ぐ固有の意義がある。
ただし、人間においてCanon TDDが一括作成を避ける理由の一部である「テストが通る状態を長く確認できないことによる心理的不安や疲労」は、エージェントには当てはまらないと推論できる。
Böckelerによる小標本の非公式探索評価（2026年、各条件2〜6試行）では、TDD指示なしに比べてエージェントの作業ループ内で1件ずつTDDを行わせると、キャッシュ読み取りを含む累計トークン消費が約3〜8.5倍に増えた。
その一方で、変異スコアや設計評価に明確な優位は観察されず、むしろ実装前に全体設計や一括のテスト先行を行った試行のほうが横断的な境界事例を捉えやすいという仮説が提示されている。
なお、本書で参照した文献の範囲には、エージェントにおける一括テスト具体化と1件ずつの反復具体化を実リポジトリ上で大規模に比較した査読研究はまだない。

以上の知見と運用上のトレードオフを踏まえ、[SKILL.md](../SKILL.md)の「テストを先に具体化し、小さな歩幅で実装する」節では、期待値の独立性を守るテスト先行と小さな歩幅での回帰確認を共通の原則としている。
そのうえで、公開境界が確定しており分割実行できる場合は一括具体化を選び、境界探索が必要な場合や利用者指定がある場合は1件ずつのTDDを選ぶという運用判断を定めている。

## カバレッジと変異スコアの根拠と限界

行カバレッジや分岐カバレッジは「そのコードを実行したか」を示すだけで、「その結果を検証したか」を示さない。
検証文が1つもなくても高いカバレッジは達成でき、人間が書いたテストスイートの規模を統制した研究（Inozemtseva & Holmes 2014）ではカバレッジと欠陥検出力の相関は低〜中程度にとどまる。
測定値を目標にした瞬間に指標としての価値が失われるGoodhartの法則のとおり、カバレッジ率を目標にすると検証の弱いテストの量産を招くため、未検証の分岐を探す補助診断に限って使う。

検証の強さを直接点検する手段が、本番コードに意図的な意味変更（変異）を入れてテストが失敗するかを確かめる変異確認である。
変異の検出と実欠陥の検出には結びつきが確認されており、カバレッジでは見えない弱い検証文をあぶり出せる（Just et al. 2014）。
ただし変異スコアにも限界がある。
人間が書いたテストでスイート規模を統制すると、変異スコアと実欠陥検出の相関も無条件には高くならない（Papadakis et al. 2018）。
また、LLM生成テストを対象としたZhaoらの再現研究（2026年）では、スイート規模が支配的な交絡要因である証拠は乏しいとされた。
同研究は、対象コードにバグがない回帰テストの設定では変異スコアが有用な比較信号になる一方、対象コード自体にすでにバグが含まれ得る設定ではカバレッジも変異スコアも信頼できる指標にならないことを示している。
したがって変異確認も数値目標にはせず、仕様から導いた振る舞いの表を前提として、主要な分岐に検証漏れがないかを点検する診断手順として用いる。

また、[SKILL.md](../SKILL.md)の「Red確認と変異確認で検出力を確かめる」節が両方の確認を求めているのは、点検する対象が異なるためである。
Red確認では、新しく足した各テストが実装の誤りを素通りして合格してしまうのではなく、契約違反に対して実際に失敗し得ることを点検する。
一方、変異確認では、対象コードの主要な分岐に入れた各変異をスイート内のいずれかのテストが検出できることを点検する。

## 参考資料

**テストの基本原則、4本柱、および設計**

- Edsger W. Dijkstra, “Structured Programming” (1969, *Software Engineering Techniques*, NATO Science Committee)。テストが欠陥の存在は示せても不在は証明できないことの原典。
- [ISTQB, *Certified Tester Foundation Level Syllabus* v4.0 (2023)](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/)。テストの7原則、同値分割、境界値分析、デシジョンテーブル、および状態遷移テストの体系。
- Vladimir Khorikov, *Unit Testing Principles, Practices, and Patterns* (Manning, 2020)。良いユニットテストの4本柱、リファクタリング耐性を最優先する考え方、および原著で区別されるmanaged依存とunmanaged依存。
- Titus Winters, Tom Manshreck, Hyrum Wright (eds.), *Software Engineering at Google* (O'Reilly, 2020)、第11章「Testing Overview」および第12章「Unit Testing」。テストサイズ（Small、Medium、Large）の定義、公開APIを通じた振る舞い検証、およびDRYよりDAMPを優先する保守性原則。
- Michael Feathers, *Working Effectively with Legacy Code* (Prentice Hall, 2004)。仕様不在の既存コードをリファクタリングする際の特性化テスト。

**テスト先行とTDDの原典および人間の実証研究**

- Kent Beck, *Test-Driven Development: By Example* (Addison-Wesley, 2003) および [Kent Beck, “Canon TDD” (Substack, 2023-12-11)](https://tidyfirst.substack.com/p/canon-tdd)。Test Listから1件ずつ具体化するCanon TDDの5手順と、事前一括テスト作成との区別。
- Steve Freeman, Nat Pryce, *Growing Object-Oriented Software, Guided by Tests* (Addison-Wesley, 2009)。外側の受入テストと内側の単体TDDによる二重ループ。
- [Birgitta Böckeler, “Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl” (martinfowler.com, 2025-10-15)](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)。仕様駆動開発（SDD）の分類。
- Nachiappan Nagappan, E. Michael Maximilien, Thirumalesh Bhat, Laurie Williams, “Realizing quality improvement through test driven development: results and experiences of four industrial teams” (*Empirical Software Engineering*, 13(3), 2008)。産業4事例での欠陥密度低下と初期工数増加。
- Hakan Erdogmus, Maurizio Morisio, Marco Torchiano, “On the Effectiveness of the Test-First Approach to Programming” (*IEEE Transactions on Software Engineering*, 31(3), 2005)。テスト先行と事後テストの比較実験。
- Yahya Rafique, Vojislav B. Mišić, “The Effects of Test-Driven Development on External Quality and Productivity: A Meta-Analysis” (*IEEE Transactions on Software Engineering*, 39(6), 2013)。27研究の全体統合とITL対照ならびに産業と学術の下位集団メタ分析。
- Davide Fucci, Hakan Erdogmus, Burak Turhan, Markku Oivo, Natalia Juristo, “A Dissection of the Test-Driven Development Process: Does It Really Matter to Test-First or to Test-Last?” (*IEEE Transactions on Software Engineering*, 43(7), 2017)。順序ではなく反復の短さと均一性が関連することを示した分解研究。
- Adrian Santos, Sira Vegas, Markku Oivo, Natalia Juristo, “A family of experiments on test-driven development” (*Empirical Software Engineering*, 26, Article 42, 2021)。12実験411名によるITLとの比較統合。

**LLMおよびエージェントにおけるテスト先行、期待値の汚染、ならびにテスト改変**

- [Noble Saji Mathews, Meiyappan Nagappan, “Test-Driven Development for Code Generation” (*ASE 2024*, arXiv:2402.13521)](https://arxiv.org/abs/2402.13521) (2024a) および [“Design choices made by LLM-based test generators prevent them from finding bugs” (2024, arXiv:2412.14137)](https://arxiv.org/abs/2412.14137) (2024b)。人手テスト事前提示の効果と、バグ入りコードに対するバグ追認スイートの発生率。
- [Sarah Fakhoury et al., “LLM-Based Test-Driven Interactive Code Generation: User Study and Empirical Evaluation” (*IEEE TSE*, 2024, arXiv:2404.10100)](https://arxiv.org/abs/2404.10100)。利用者確認つきテスト先行（TiCoder）の実験。
- [Dong Huang et al., “AgentCoder: Multi-Agent-based Code Generation with Iterative Testing and Optimisation” (2023, arXiv:2312.13010)](https://arxiv.org/abs/2312.13010) および [Dong Huang et al., “Measuring the Influence of Incorrect Code on Test Generation” (2024, arXiv:2409.09464)](https://arxiv.org/abs/2409.09464)。テスト設計役の文脈分離によるテスト正確度向上と、誤コード提示による正確度低下。
- [Michael Konstantinou, Florian Tambon, Mike Papadakis, “On the risk of coding before testing: An empirical study on LLM-based test generation workflow” (2026, arXiv:2607.05139)](https://arxiv.org/abs/2607.05139)。同一会話での事後テスト生成におけるコードバイアスと、新規会話での仕様ベーステスト先行による欠陥検出率改善。
- [Xiancai Chen et al., “Revisit Self-Debugging with Self-Generated Tests for Code Generation” (2025, arXiv:2501.12793)](https://arxiv.org/abs/2501.12793)。自己生成テストの誤りが自己修復に与える影響の検証。
- [Ziqian Zhong et al., “ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases” (2025, arXiv:2510.20270)](https://arxiv.org/abs/2510.20270)。矛盾テストに対する不正合格率と、中断報告手段の効果およびモデル差。
- [Birgitta Böckeler, “TDD inside the agent loop - theater or actual value?” (martinfowler.com, 2026-08-10)](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html)。エージェント内部でのTDD指示によるトークン増加と非公式探索評価。

**カバレッジと変異テスト**

- Laura Inozemtseva, Reid Holmes, “Coverage is not strongly correlated with test suite effectiveness” (*ICSE 2014*)。人間が書いたテストでのスイート規模統制下におけるカバレッジと検出力の相関。
- René Just et al., “Are mutants a valid substitute for real faults in software testing?” (*FSE 2014*)。変異と実欠陥の結合。
- Mike Papadakis et al., “Are Mutation Scores Correlated with Real Fault Detection? A Large Scale Empirical Study on the Relationship Between Mutants and Real Faults” (*ICSE 2018*)。人間が書いたテストでのスイート規模統制下における変異スコアの限界。
- [Junda Zhao, Shurui Zhou, Eldan Cohen, “Do Coverage and Mutation Scores of LLM-Generated Test Suites Correlate with Their Effectiveness? (Replicability Study)” (2026, arXiv:2607.22880)](https://arxiv.org/abs/2607.22880)。LLM生成テストにおけるカバレッジと変異スコアの有効条件と、対象コードがバグを含む場合の不安全性。
