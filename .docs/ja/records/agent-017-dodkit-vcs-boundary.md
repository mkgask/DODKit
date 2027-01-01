# 決定記録: agent-017-dodkit-vcs-boundary

## メタデータ
- 作成日: 2027-01-01
- スコープ: DODKit が配布するテンプレートを DOD の責務範囲内に保ち、ソース管理のライフサイクル方針はプロジェクト固有の開発指示へ委譲する。

## 注記
- このファイルは追記専用の議論履歴です。
- ここに可変の追跡項目（status、remaining work、open action items）を追加しないでください。
- 事実が拘束力のある実装制約になった場合は、DECISIONS.yml に昇格します。

## エントリー一覧

### Entry 0001 (2027-01-01)
- Why now: DODKit の指示によって、エージェントがソース管理上のブランチを作成・利用し、同等の変更を別々の履歴に含めることで、後のマージを難しくする事象が報告されたため。現行テンプレートには、ブランチを再利用・作成・切替・マージ・報告する条件が明確に定義されていない。
- Findings / trade-offs: DOD.md は既に DOD をリポジトリ配置から独立させ、決定、議論履歴、実装、検証に焦点を当てている。DODKit はこの方法を支援するが、リポジトリのソース管理ライフサイクルを所有しない。プロジェクト固有のブランチ選択、commit、push、merge、rebase、review の規則は MyDevSetup、プロジェクトの AGENTS.md、または有効なプロジェクト決定に属する。DODKit が持てるのは、既存作業状態の維持と、外部の許可に基づいてエージェントが実際に行ったソース管理操作の報告までである。templates/ 内で主な逸脱が見つかったのは、templates/agent.md の commit、push、branch、merge 規則と、templates/skills/implementation-validation.skill.md の Git 固有の `git diff` 文言だった。templates/discussion-record.md と他のスキルには削除すべきソース管理ライフサイクル方針がない。
- Current conclusion: DODKit はツール中立を維持する。エージェントから規範的なソース管理ライフサイクル方針を削除し、Git 固有の差分表現を一般的な変更内容確認へ置き換える。狭い安全境界として、DODKit は明示的なユーザー依頼またはプロジェクト固有の許可なしにソース管理操作を開始せず、現在のリポジトリ状態を維持し、実行したソース管理操作を報告する。
- Promotion to DECISIONS.yml: pending discussion validation
- Evidence / references (optional): DOD.md の Applicability and Scope、templates/agent.md の Verification Rules と Version Control Rules、templates/skills/implementation-validation.skill.md の Guardrails、分岐履歴上で同等コミットが重複したというユーザー報告。

### Entry 0002 (2027-01-01)
- Why now: 有効な決定へ昇格する前に、候補となる DODKit の責務境界を検証するため。
- Findings / trade-offs: Git ワークフローを規定すると、DOD のツール中立性を超え、外部の MyDevSetup と衝突し、それでもブランチ再利用の選択肢が未定義のまま残る。一方で、リポジトリ安全に関する指示をすべて削除すると、エージェントが安易にソース管理操作を行って既存作業を破壊する余地が生じる。狭くツール中立な禁止事項と報告規則なら、ブランチ戦略を定義せずに両方の懸念を解消できる。
- Current conclusion: discussion validation は通過。ソース管理ライフサイクル方針をプロジェクト固有の指示へ委譲しつつ、リポジトリ状態の維持、ソース管理操作の明示的許可、実行した操作の報告を必須とする責務境界を DODKit の決定として昇格する。
- Promotion to DECISIONS.yml: promoted -> agent-017-dodkit-vcs-boundary、agent-017-1 から agent-017-4
- Evidence / references (optional): この議論の当初目的、DOD.md のリポジトリ配置非依存、templates/agent.md、templates/discussion-record.md、templates/skills/*.skill.md の範囲限定レビュー。

### Entry 0003 (2027-01-01)
- Why now: 承認済み DODKit ソース管理境界の実装および closeout 結果を記録するため。
- Findings / trade-offs: templates/agent.md はソース管理のライフサイクル選択を委譲し、ローカルのリポジトリ状態を維持し、状態変更操作に明示的許可を求め、DOD が実行した操作を報告するよう更新した。templates/skills/implementation-validation.skill.md は `git diff` の代わりにツール中立な変更内容レビューを使う。対応する日本語テンプレートも更新した。templates/discussion-record.md と他のスキルはソース管理操作を規定していないため変更不要だった。
- Current conclusion: 実装は昇格済み境界に一致し、インストーラーの全機能テストが通過した。DOD.md は既存スコープが適切なため変更していない。長い agent-002-8 決定にある既存の YAML 構文問題は今回の変更範囲外として残す。
- Promotion to DECISIONS.yml: agent-017-dodkit-vcs-boundary と agent-017-1 から agent-017-4 を implementation approved
- Evidence / references (optional): `bash tests/install.test.sh`、templates と日本語翻訳に対する対象 `rg`、変更テンプレートに対する `git diff --check`。

### Entry 0004 (2027-01-01)
- Why now: ソース管理の報告が条件付きであることを明確にし、DOD エージェントへ操作を促す指示として読まれる余地を除くため。
- Findings / trade-offs: 報告命令から始まる文は、操作が期待されているという推論を読者に促す可能性がある。「DOD エージェントがソース管理操作を実行した場合は」という明示的な条件から始めれば、実際に発生した許可済み操作についてはすべて報告しつつ、その曖昧さを除ける。
- Current conclusion: 報告規則は DOD エージェントがソース管理操作を実際に実行した後だけに適用する。操作を開始する指示として解釈してはならない。
- Promotion to DECISIONS.yml: agent-017-3-report-vcs-actions の文言を明確化し、承認済み status は維持
- Evidence / references (optional): templates/agent.md と .docs/ja/templates/agent.md の英日文言レビュー。

### Entry 0005 (2027-01-01)
- Why now: 承認済みの DODKit ソース管理責務境界と利用者向け文書を整合させるため。
- Findings / trade-offs: README は DOD の成果物とワークフローを説明していたが、ソース管理ライフサイクル方針がプロジェクト固有の開発指示に属することを説明していなかった。簡潔な責務範囲セクションを追加することで、DODKit の指示をブランチ、commit、公開、merge、rebase、review の方針として扱う誤解を防ぎつつ、プロジェクト固有のソース管理要件をプロジェクト決定として記録できることも明確になる。
- Current conclusion: 英語版と日本語版 README が境界を文書化した。DOD.md は変更せず、DOD 自体も再定義していない。
- Promotion to DECISIONS.yml: なし。agent-017-dodkit-vcs-boundary に対する文書整合
- Evidence / references (optional): README.md、.docs/ja/README.md、両ファイルへの `git diff --check`。

## 追記テンプレート（EOFにコピーして追記）

### Entry {next-sequence} ({timestamp})
- Why now:
- Findings / trade-offs:
- Current conclusion:
- Promotion to DECISIONS.yml:
- Evidence / references (optional):
