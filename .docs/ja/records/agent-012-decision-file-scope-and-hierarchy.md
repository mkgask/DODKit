# Decision Record: agent-012-decision-file-scope-and-hierarchy

## メタデータ
- 作成日: 2026-07-18
- スコープ: プロジェクト全体の制約を維持しながら、DOD の有効な決定事項を入れ子のディレクトリ単位で適用できるかを決める

## 注記
- このファイルは追記専用の議論履歴です。
- 可変の追跡項目（status、残作業、アクション項目）は追加しないでください。
- 未解決事項の一覧を残さないでください。確認が必要な場合はチャットで質問し、解決した事実を追記してください。
- 事実が実装を拘束する条件になった場合は、DECISIONS.yml に昇格してください。
- 各エントリは議論が許す範囲で短く保ってください。
- 証拠や詳細な昇格メタデータは任意です。エントリだけで明確な場合は省略してください。

追記規則:

- EOF の末尾にのみ追記し、過去のセクションは編集しないでください。
- status や残作業の追跡は追加しないでください。

## エントリ一覧

### エントリ 0001（2026-07-18）
- 議論の契機: 現在のリポジトリで実装したいものはルートの `install.sh` とルートの `DECISIONS.yml` だけですが、将来は複数のコンポーネントや、異なる言語で書かれた内部モジュールを含むアプリケーションになる可能性があります。`AGENTS.md` はディレクトリごとに入れ子で配置できるため、ルートだけを前提にリポジトリが成長する前に、`DECISIONS.yml` のスコープモデルを検討する必要があります。
- 発見事項 / トレードオフ: DOD では現在、`DECISIONS.yml` を有効な決定事項と実装拘束条件の正本として定義しています。リポジトリのドキュメント、エージェントテンプレート、インストーラーはすべてルートファイルを共有ワークスペース成果物として扱い、インストーラーは上書きから保護しています。既存の決定階層は、カテゴリと `sub_decisions` による1つの YAML 文書内の階層であり、ファイルシステム上の探索や継承は定義していません。ルートファイルだけに保つ方式は最も単純で、コンポーネントをまたぐ契約も見えやすいため、現在のインストーラースコープには十分です。一方、任意のディレクトリに独立した決定ファイルを許すと、どの制約がファイルに適用されるか、親子の衝突をどう解決するか、コンポーネント横断の決定をどこに置くか、エージェントが兄弟や子孫ディレクトリまで確認する必要があるかが不明確になります。限定した候補方針は、ルートの `DECISIONS.yml` をプロジェクト全体の基準として維持し、入れ子の `DECISIONS.yml` はそのディレクトリ配下に追加で適用される制約として任意に許可し、ルートから最も近い祖先までのファイルを順に解決し、コンポーネント横断の制約はルートに置き、親子の衝突はより具体的な値を黙って選ぶのではなく検証失敗にすることです。確立済みの複数形のファイル名 `DECISIONS.yml` は変更しません。`DECISION.yml` を導入すると不要な用語の揺れが生じます。
- 現時点の結論: リポジトリは将来的にスコープ付き階層へ進めるべきですが、すべてのディレクトリを独立した意思決定単位にするべきではありません。小規模プロジェクトと現在の `install.sh` 実装では、ルートだけの形が有効です。将来の階層実装では、ルートの決定を全体に適用し、入れ子の決定をサブツリーへの追加制約として適用すること、そしてその挙動を有効にする前に探索、識別子、衝突、検証の規則を明示することが必要です。この方向なら、現在の正本をルートに置く方針と走査性を保ちながら、複数モジュールのアプリケーションにも対応できます。
- DECISIONS.yml への昇格: なし。候補方針は昇格前の discussion-validation の準備ができています
- 証拠 / 参照（任意）: `DOD.md`; `README.md`; `templates/agent.md`; `templates/DECISIONS.yml`; `install.sh`; `tests/install.test.sh`; `records/agent-004-installer-template-details.md`; `records/agent-005-lightweight-template-roles.md`; `records/agent-006-agent-orchestration-model.md`; `records/agent-007-phase-verification-model.md`; `records/agent-010-decision-single-field.md`

## 追記テンプレート（コピーして EOF に追記）

### エントリ {next-sequence}（{timestamp}）
- 議論の契機:
- 発見事項 / トレードオフ:
- 現時点の結論:
- DECISIONS.yml への昇格:
- 証拠 / 参照（任意）:
 証拠 / 参照（任意）:

### エントリ 0002（2026-07-18）
- 議論の契機: 候補となる階層方針を、拘束力のある決定にする前に、当初の目的と現在有効な DOD およびインストーラーの制約に照らして検証するため。
- 発見事項 / トレードオフ: discussion-validation では、現在の決定仕様、エージェントガイダンス、インストーラーマニフェストと上書き保護、対象を絞ったインストーラーテスト、テンプレートスコープ、軽量な決定構造、オーケストレーション、フェーズ検証、単一 decision フィールドに関する関連 records を確認しました。候補方針はルートの正本と現在のルート対象インストールを維持し、将来の複数モジュールのスコープ問題に対応しつつ、親子の衝突を黙って解決しません。また、DOD の2フェーズモデルも変更しません。正確な探索アルゴリズム、決定識別子の規則、マージ表現、入れ子ファイルの実行時サポートは、後続の実装議論まで意図的に非拘束とします。
- 現時点の結論: 候補方針は当初の目的と現在有効な制約に適合します。ルート正本、祖先からの追加スコープ、スコープ横断の衝突検証、実行時有効化の延期を agent-012 の決定ファミリーとして昇格します。
- DECISIONS.yml への昇格: promoted -> agent-012-decision-file-scope-and-hierarchy, agent-012-1-root-baseline, agent-012-2-nested-additive-scope, agent-012-3-cross-scope-conflict, agent-012-4-hierarchy-runtime-deferred
- 証拠 / 参照（任意）: `DOD.md`; `README.md`; `templates/agent.md`; `templates/DECISIONS.yml`; `install.sh`; `tests/install.test.sh`; `DECISIONS.yml`; `.docs/ja/DECISIONS.yml`
- 証拠 / 参照（任意）: `DOD.md`; `README.md`; `templates/agent.md`; `templates/DECISIONS.yml`; `install.sh`; `tests/install.test.sh`; `DECISIONS.yml`; `.docs/ja/DECISIONS.yml`

### エントリ 0003（2026-07-18）
- 議論の契機: 非対話環境における、前回定めた衝突時の挙動を再検討するため。適用対象の親子関係から決定的な解決方法を導け、ユーザー入力なしに一度の実行で完了することが期待される環境では、検証を停止することが望ましくない場合があります。
- 発見事項 / トレードオフ: 非対話の CI やバッチ実行では質問に回答できないため、親子衝突のすべてで停止すると、スコープの具体性による明示的な順序がある場合でも一度の実行が失敗します。警告を出して狭いスコープの子決定を選ぶことは、親を黙って上書きすることとは異なります。診断には対象パス、決定 ID、衝突した制約、適用したフォールバックを含められます。対話実行では、判断が必要な衝突について引き続きユーザーへ質問します。このフォールバックは、親子関係が明確な衝突に限定します。同一スコープの重複、兄弟間の曖昧性、決定 ID が不明な場合、または決定的なスコープ関係がない衝突は、安全な自動選択肢がないため、引き続き検証失敗とします。
- 現時点の結論: 親子衝突の規則を変更し、対話実行では解消に必要な詳細を示してユーザーへ質問し、非対話実行ではスコープ関係が明確な場合に警告を出して狭いスコープの子決定を適用し、作業を継続します。解決不能な曖昧性は検証失敗として残し、診断、対話的解決、非対話フォールバックを明示する決定を追加します。
- DECISIONS.yml への昇格: promoted -> agent-012-3-cross-scope-conflict, agent-012-5-actionable-conflict-resolution
- 証拠 / 参照（任意）: `DOD.md`; `templates/skills/discussion-validation.skill.md`; `DECISIONS.yml`; `records/agent-012-decision-file-scope-and-hierarchy.md`

### エントリ 0004（2026-07-18）
- 議論の契機: 現在のルート対象インストーラーの挙動を維持しながら、承認済みのスコープ方針をプロジェクト文書とエージェントテンプレートへ実装するため。
- 発見事項 / トレードオフ: `DOD.md` と `templates/agent.md` は、DOD が言語、ランタイム、プロジェクト構成、コンポーネント、成果物種別を問わず適用できることを記述するよう更新しました。プロジェクトレベルの `DECISIONS.yml` を基準とし、スコープ付き決定ファイルは明示的に有効化されるまで使わず、実行可能なテストハーネスがないプロジェクトでは決定的な検証を行う契約を明示しました。スコープ衝突の診断と対話／非対話のフォールバックも記述しましたが、入れ子ファイルの探索を有効化せず、`install.sh` も変更していません。日本語ミラーも同じ運用上の意味へ更新しました。
- 現時点の結論: 文書実装は、承認済みのルート基準、追加的なスコープ制約、階層ランタイムの延期、明示的な衝突方針を維持しています。成果物汎用化は既存の DOD フェーズと検証契約の明確化であり、新しい実行時挙動を追加しないため、新しい有効決定は不要です。
- DECISIONS.yml への昇格: 新規決定なし。実装検証後、agent-012 の決定ファミリーを実装承認へ進めます。
- 証拠 / 参照（任意）: `DOD.md`; `templates/agent.md`; `.docs/ja/DOD.md`; `.docs/ja/templates/agent.md`; `install.sh`; `tests/install.test.sh`

### エントリ 0005（2027-01-01）
- 議論の契機: アプリケーションの決定一覧は、各決定ノードが軽量でも、増え続けると走査しにくくなるため。ディレクトリスコープの `DECISIONS.yml` はコンポーネントへの適用範囲には対応できるが、1つのプロジェクト全体に属する決定集合のカテゴリ別肥大化は解決しない。
- 発見事項 / トレードオフ: 候補となるファイル規約は `DECISIONS.<area>.yml` で、必要なら `DECISIONS.<area>.<topic>.yml` のようにさらに分割する。これらは暗黙のディレクトリスコープではなく、同じプロジェクト全体の決定集合を分割したシャードとする。`DECISIONS.yml` は入口のまま残し、シャードを明示列挙する。glob による探索やファイル名・ディレクトリ位置だけで有効化しない。manifest により追加・削除がレビューしやすくなり、隠れたファイルを避けながら、DOD が特定カテゴリ分類を強制せず再帰的な細分化を可能にする。DOD は明示的かつ完全で曖昧さのない決定集合という不変条件を扱い、DODKit は任意の manifest 規約、解決手順、重複ID検証、分割ガイドを扱う。現在先送り中のディレクトリ階層実行は変更しない。
- 現時点の結論: 候補方針は、明示参照された `DECISIONS.*.yml` カテゴリシャードを許可し、さらにファイル名セグメントを増やせるようにし、別の有効な決定でスコープ上の意味を与えない限り、列挙された全ファイルを同じプロジェクト決定集合とし、ルート `DECISIONS.yml` から宣言させる。ファイル名だけでシャードを自動探索しない。
- DECISIONS.yml への昇格: discussion validation 待ち
- 証拠 / 参照（任意）: `DECISIONS.yml` の agent-012 family、DOD.md の Applicability and Scope、templates/agent.md の scope-resolution inputs、カテゴリ肥大化前に分割したいというユーザー提案。

### エントリ 0006（2027-01-01）
- 議論の契機: 明示的カテゴリシャード方式を、既存の root baseline、scoped hierarchy、有効な軽量決定契約に照らして検証するため。
- 発見事項 / トレードオフ: manifest 型シャードは root を正本入口として保ち、ディレクトリベースのスコープを有効化しないため、保留中の入れ子ファイル実行と競合しない。root がすべてのシャードを明示するため、ファイルサイズを減らしても開始地点としての `DECISIONS.yml` は弱まらない。重複ID、列挙されたファイルの欠落、同一スコープ競合は検証失敗とする。より深い `DECISIONS.<area>.<topic>.yml` は組織上のラベルにすぎず、意味は暗黙の深さではなくプロジェクト決定と内容から決まる。この方式は任意なので、小規模プロジェクトは単一ファイルのままでよい。
- 現時点の結論: discussion validation は通過。明示的な同一プロジェクト決定シャード規約と検証契約を昇格し、DOD.md、README.md、agent、template と英日版を更新する。
- DECISIONS.yml への昇格: promote -> agent-012-6-explicit-category-shards、agent-012-7-shard-validation
- 証拠 / 参照（任意）: エントリ 0005；agent-012-1 から agent-012-5；DOD.md；現在の template package。

### エントリ 0007（2027-01-01）
- 議論の契機: 明示 manifest によるカテゴリ shard の実装と closeout validation を記録するため。
- 発見事項 / トレードオフ: DOD.md は同一プロジェクトの shard とディレクトリスコープ決定を区別し、root DECISIONS.yml を entrypoint と定義した。任意の decision_files manifest、明示パスだけの読み込み、ファイル存在と一意ID検証を agent と5 skills へ実装した。DECISIONS.yml template と README は DECISIONS.<area>.yml とさらに深い名前の例を示す。英日成果物は同期済みで、入れ子ディレクトリスコープ実行は agent-012-4 のまま保留する。
- 現時点の結論: 実装は agent-012-6 と agent-012-7 に一致する。小規模プロジェクトは単一ファイルを維持でき、成長したプロジェクトは自動探索や曖昧な階層なしに明示的なカテゴリ所有で早期分割できる。2決定を実装承認する。
- DECISIONS.yml への昇格: implementation approved -> agent-012-6-explicit-category-shards、agent-012-7-shard-validation
- 証拠 / 参照（任意）: `bash tests/install.test.sh`；英日 DECISIONS template の Ruby YAML parse；manifest と非自動探索の対象チェック；`git diff --check`。

### エントリ 0008（2027-01-01）
- 議論の契機: DOD 本体がなお `records/{discussion-id}.md` を直接指定し、DODKit template も workspace root の `records/` を前提にしているため。カテゴリ shard を使い始めると決定ファイル群が各ディレクトリを圧迫する可能性もある。
- 発見事項 / トレードオフ: DOD が所有すべきなのは履歴の意味と明示的な link であり、物理パスではない。DODKit は既に管理対象を `.dodkit` 配下へ置いているため、頻繁な探索を要しない追記専用履歴の既定先として `.dodkit/records/` は自然である。決定 shard については数が増えたときだけ `.dodkit/decisions/` へまとめる任意の配置とし、root やアプリ単位の `DECISIONS.yml` は基準として残す。少数の `DECISIONS.*.yml` は見通しがよければ基準ファイルの隣に置ける。実際の shard はすべて `decision_files` で明示し、record link は所有する決定ファイルから解決する。
- 現時点の結論: 候補方針は、具体的な `records/` パスを DOD から DODKit の既定へ移す。DODKit は新規 record を最も近い所有スコープの `.dodkit/records/` に置き、shard を `.dodkit/decisions/` へ置けるが必須にはしない。隣接した `DECISIONS.*.yml` も小規模構成として有効なままとする。
- DECISIONS.yml への昇格: discussion validation 待ち
- 証拠 / 参照（任意）: DOD.md の物理パス参照、templates/agent.md と5 skills、導入済み `.dodkit/templates/discussion-record.md`、agent-012 の shard 決定。

### エントリ 0009（2027-01-01）
- 議論の契機: 候補となる DOD/DODKit 配置分担を、root baseline、ディレクトリ scope、明示 shard manifest に照らして検証するため。
- 発見事項 / トレードオフ: この分担なら DOD は link 可能な議論履歴だけを要求するため layout 非依存を保てる。DODKit は安定した隠しデータ配置を得るが、`.dodkit` を唯一の配置にはしない。明示 link で record の場所を上書きでき、明示した `decision_files` path は `.dodkit/decisions/` と隣接ファイルのどちらでもよい。最も近い適用対象の決定 scope が既定を決めるため、アプリ単位 `DECISIONS.yml` は各自の `.dodkit/records/` を使える。同一プロジェクトのカテゴリ shard は所有 root scope の record 集合を共有し、既存リポジトリは明示した旧 path を暗黙に移動させない。
- 現時点の結論: discussion validation は通過。DODKit の配置ルールを2つ昇格し、DOD.md から固定物理パスを除き、template、例、skill、README を `.dodkit/records/` と任意の `.dodkit/decisions/` 既定へ更新する。
- DECISIONS.yml への昇格: promote -> agent-012-8-dodkit-record-location、agent-012-9-optional-dodkit-decision-store
- 証拠 / 参照（任意）: エントリ 0008；agent-012-1 から agent-012-7；DOD の layout 非依存；DODKit installer 管理の `.dodkit/templates/` 規約。

### エントリ 0010（2027-01-01）
- 議論の契機: DODKit の `.dodkit` 配置既定に関する実装と closeout validation を記録するため。
- 発見事項 / トレードオフ: DOD.md は物理的な records path を固定せず、link 可能な議論 record だけを要求するようにした。DODKit template は、適用対象を所有する決定 scope と同じ階層の `.dodkit/records/` を新規 record の既定とし、既存・代替 path への明示 link を維持する。任意の `.dodkit/decisions/` は増えた shard の集約先として文書化し、少数なら所有 `DECISIONS.yml` の隣に置ける。agent、5 skills、README、decision templates を英日同期し、ディレクトリ scope を暗黙に有効化していない。
- 現時点の結論: 実装は agent-012-8 と agent-012-9 に一致する。既存の明示 record path は有効で、DODKit の既定が必須の物理配置にはならない。2決定を実装承認する。
- DECISIONS.yml への昇格: implementation approved -> agent-012-8-dodkit-record-location、agent-012-9-optional-dodkit-decision-store
- 証拠 / 参照（任意）: `bash tests/install.test.sh`；Ruby YAML parsing；物理 path、明示 link、`.dodkit/records/`、`.dodkit/decisions/` の有無対象チェック；`git diff --check`。
