# 議論記録: agent-016-decision-granularity

## メタデータ
- Created At: 2026-12-18
- Scope: サブ決定を制限なく分解し、昇格する決定ノードを可能な限り小さく保つ

## 注意
- このファイルは追記専用の議論履歴です。
- 更新が前提の追跡項目（status、残作業、未完了アクション項目）を書かないでください。
- 未解決質問の管理台帳として使わず、確認が必要な内容はチャットで質問し、回答後に事実だけを追記してください。
- 事実が実装拘束条件になったら、DECISIONS.yml に昇格してください。
- 各エントリは、その議論で必要な最小限の長さに保ってください。
- 根拠や詳細な昇格メタデータは任意です。なくても意味が通るなら省略して構いません。

記録の境界:
- 1つの記録は1つのまとまった意思決定テーマに絞ってください。独立した質問、コンポーネント、またはフォローアップが現れたら、無関係な履歴を延長せず、新しい `discussion-id` の記録を開始してください。その議論が前の記録から続く場合は、`Evidence / references` に前の記録を記載してください。
- 実務上の一覧性シグナルとして、記録が概ね10エントリまたは1,000語に達したら、自然な区切りでいったん閉じ、新しい `discussion-id` の記録へ続けてください。これはヒューリスティックであり、固定上限ではありません。次のエントリが同じテーマで簡潔かつレビュー可能な場合に限り、現在の記録を続けてください。

追記ルール:
- 既存セクションは書き換えず、末尾追記のみ。
- status や残作業の追跡項目を書かないでください。

## エントリ一覧

### エントリ 0001（2026-12-18）
- Why now: 現行ガイダンスは、明確化に必要なら決定を約3行まで許容し、decision-promotion skill も過積載なら分割するとしか述べていません。このため、AIが長く複数ルールを束ねた決定を書き、分解を避ける余地が残っています。
- Findings / trade-offs: 現在の目的は、拘束条件を単一の `decision` フィールドに保ちながら、DECISIONS.yml の一覧性を維持することです。階層はすでに入れ子の `sub_decisions` に対応しているため、個数や深さを制限すると決定ノードの細分化と相反します。恣意的な分割を避けるため、各ノードを独立して拘束力を持つ最小の条件とし、個数と階層深さは任意とする方向が候補です。
- Current conclusion: 候補方針: 各決定を可能な限り小さく分け、独立して拘束力を持つ条件を1ノードに1つずつ記述する。サブ決定の個数と入れ子の深さには上限を設けない。各決定自体は簡潔に保ち、旧来の「約3行まで」を別々のルールをまとめる許可として扱わない。
- Promotion to DECISIONS.yml: none
- Evidence / references（optional）: DECISIONS.yml（`agent-010-1-decision-single-field-length`）；`templates/DECISIONS.yml`；`templates/skills/decision-promotion.skill.md`；ユーザー報告の冗長化問題

### エントリ 0002（2026-12-18）
- Why now: 昇格前に、候補方針を元の目的と有効な制約に照らして検証する。
- Findings / trade-offs: 候補方針は、報告された冗長化に対して分割を任意ではなく必須にすることで直接対応します。単一の `decision` フィールドを維持し、各ノードを独立して拘束力を持つ小さな単位に保ち、分割を妨げる個数・階層深さの上限は設けません。「独立して拘束力を持つ最小単位」とすることで、意味のない断片への分割を避けます。
- Current conclusion: この方針は、実装拘束条件を明示しながら決定一覧を走査しやすく保つ目的に合致します。`agent-010-1-decision-single-field-length` を、最小単位への分割を必須とする契約へ置き換え、決定テンプレートと decision-promotion skill を英日で同期します。
- Promotion to DECISIONS.yml: promote/update -> agent-010-1-decision-single-field-length
- Evidence / references（optional）: エントリ 0001；親決定 `agent-010-decision-single-field`；`DECISIONS.yml`；`templates/DECISIONS.yml`；`templates/skills/decision-promotion.skill.md`

### エントリ 0003（2026-12-18）
- Why now: 昇格した決定契約の実装結果と完了検証を記録する。
- Findings / trade-offs: 正本の決定、決定テンプレート、decision-promotion skill を英日で更新しました。installer の関数テストは成功し、編集ファイルの診断エラーはなく、現行ファイルから旧来の「3行程度まで」の許容表現を除去しました。
- Current conclusion: 実装により、簡潔で独立して拘束力を持つ決定ノードを必須とし、サブ決定の個数・階層深さを無制限に許容し、別々の拘束条件の混在や恣意的な階層上限を認めない契約になりました。昇格した決定は実装承認可能です。
- Promotion to DECISIONS.yml: none
- Evidence / references（optional）: `bash tests/install.test.sh`（[PASS] install.sh function-level tests passed）；`DECISIONS.yml`；`.docs/ja/DECISIONS.yml`；`templates/DECISIONS.yml`；`.docs/ja/templates/DECISIONS.yml`；英日 decision-promotion skill テンプレート

### エントリ 0004（2027-01-01）
- Why now: DOD.md の契約節と対応する agent/skill の文言が、不変条件、非目標、受け入れ基準、失敗条件を各決定ノードに必要な内容としてAIに解釈させうるため。
- Findings / trade-offs: 既存の粒度決定は、すでに1ノード1つの独立拘束ルールと、個数・深さに上限のないサブ決定を要求している。契約は各ノード単位ではなく、関連する決定集合全体として完全であるべきだ。4つの名称は契約上の有用な例だが、必須の4部構成スキーマではない。親ノードは全体意図を示し、独立して拘束力を持つルールや、該当する不変条件、非目標、受け入れ条件、失敗条件は、必要に応じて小さな子決定にする。親要約へ子の全ルールを繰り返すことを要求すると、軽量なノードという目的を損なう。
- Current conclusion: 候補方針は、契約の完全性を決定集合単位で定義し、4分類を各ノードのチェックリストではなく例として扱い、独立して拘束する契約詳細を別ノードに分解し、親要約は子ルールを重複させない簡潔なものにする。
- Promotion to DECISIONS.yml: discussion validation 待ち
- Evidence / references（optional）: DOD.md の Decision Contract、templates/agent.md の Gate A、templates/skills/decision-promotion.skill.md、templates/skills/discussion-validation.skill.md、有効な決定 agent-010-1-decision-single-field-length。

### エントリ 0005（2027-01-01）
- Why now: 昇格前に軽量な契約構造の候補を検証するため。
- Findings / trade-offs: 実装を拘束するルールは適用対象の決定集合にすべて残るため完全性を保ちつつ、各ノードへ4分類の水増しを強制しない。既存の独立拘束最小単位ルールを拡張するだけで、単一 decision フィールド、成果物所有、ライフサイクルは変更しない。親ノードは全体意図だけを持ち、子ノードに独立して拘束力を持つ詳細を載せられる。4つの名称は漏れ確認のための例として残し、すべての決定が持つフィールドにはしない。
- Current conclusion: discussion validation は通過。決定集合レベルの契約完全性と独立ノード分解を要求するサブ決定を昇格し、DOD.md と配布する agent、decision、skill テンプレートを英日で整合させる。
- Promotion to DECISIONS.yml: promote -> agent-010-2-lightweight-contract-decomposition
- Evidence / references（optional）: エントリ 0004；agent-010-1-decision-single-field-length；DOD.md の Decision Contract。

### エントリ 0006（2027-01-01）
- Why now: 軽量な決定契約に関する実装と closeout validation を記録するため。
- Findings / trade-offs: DOD.md は契約の完全性を関連する決定集合全体の性質とし、4つの名称は必須スキーマではなく関心の例と定義し、独立して拘束力を持つ各ルールを簡潔なノードにする。配布する agent と validation/promotion skills もこの形を実施し、DECISIONS.yml の例は短い親と短い子ルールを示す。英日成果物は同期済みである。
- Current conclusion: 実装は agent-010-2-lightweight-contract-decomposition に一致する。installer の関数テストと対象文言チェックが通過し、決定を実装承認可能とする。
- Promotion to DECISIONS.yml: implementation approved -> agent-010-2-lightweight-contract-decomposition
- Evidence / references（optional）: `bash tests/install.test.sh`；`git diff --check`；DOD.md と英日 templates に対する契約文言の対象チェック。

## 追記テンプレート（同一ファイル末尾にコピーして追記）

### エントリ {next-sequence}（{timestamp}）
- Why now:
- Findings / trade-offs:
- Current conclusion:
- Promotion to DECISIONS.yml:
- Evidence / references（optional）:
