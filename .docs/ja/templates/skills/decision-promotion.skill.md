---
name: decision-promotion
description: 'Run the DOD decision-promotion step after discussion-validation passes. Use for converting approved discussion results into active decision objects across the manifest-resolved decision set, including contracts, statuses, links, and sub-decision structure.'
user-invocable: false
---

# 決定昇格

## 目的
このスキルは Gate A の手順 3、すなわち decision promotion のために使う。
役割は、root `DECISIONS.yml` と `decision_files` manifest から解決した決定集合へ、検証済みの議論結果を明示的な active decisions として変換し、実装に効くルールが record にだけ残らないようにすることである。

## 必須入力
- 議論 ID
- link された議論 record の最新の検証済み結論。DODKit の既定: `.dodkit/records/{discussion-id}.md`
- 解決済み決定集合上の現在の対象決定と status
- 検証済み shard manifest と各関心を所有するファイル
- discussion-validation が列挙した promotion targets

## 手順
1. validation 通過を確認する。
   discussion-validation が方向を明示的に受理し、何を昇格または更新すべきかを示した後にのみ開始する。
2. 正しい decision shape を選ぶ。
   承認された各拘束条件を、独立して拘束力を持つ最小の decision node に分解する。各ノードを簡潔な1つの拘束ルールに保ち、ノード数を減らすために別々の拘束条件をまとめない。必要な個数・階層深さの sub-decision を追加し、個数や深さに固定上限を設けない。ただし、拘束条件を独立した意味が失われるほど細分化しない。説明内容は `decision` 単一フィールドへ集約する。
3. 新たに binding になったルールをすべて昇格する。
   検証済み結果から、実装に効く拘束条件を解決済み集合内の所有ファイルへ移す。横断ルールは root `DECISIONS.yml`、カテゴリ固有ルールは明示列挙済み shard に置く。active rules を link された議論 record にだけ残さない。
4. decision contract を決定集合レベルで充足させる。
   次の実装判断に必要な独立拘束ルールを関連する決定集合ですべて扱う。invariants、non-goals、acceptance criteria、failure criteria は4部構成ではなく確認対象の例として扱い、独立して拘束力を持つルールは親ノードへまとめず、各々を簡潔な独立ノードとして昇格する。
5. status と linkage を更新する。
   影響対象の決定 status を適切な議論状態または実装状態へ進め、正しい `link` が実際の議論 record を指していることを確認する。明示 link を維持し、DODKit の既定: `.dodkit/records/{discussion-id}.md`。
6. promotion coverage を確認する。
   広い履歴を読み直さなくても、別の実装者が次の変更を正しく進められるだけの決定集合になっているかを確かめる。
7. 昇格結果を報告する。
   何を昇格したか、何を更新したか、そして拘束条件ではないため record に残す不確実性が何かを明示する。

## ガードレール
- discussion-validation が曖昧または不通過なら昇格を始めない。
- 新しい active constraints を叙述だけに隠さない。
- 各 decision node を可能な限り小さく保ち、独立して拘束力を持つルールを1つだけ含める。
- sub-decision の個数と入れ子の深さに上限を設けない。
- 独立した拘束条件をまとめず、拘束条件が独立した意味を失うほど細分化もしない。
- 昇格後の決定エントリで説明フィールドの分割を再導入しない。
- root と各 shard は簡潔に保つが、実装ドリフトを防ぐために必要なルールは省略しない。

## 完了条件
- 解決済み決定集合の適切な所有ファイルが、検証済み議論の binding outcomes をすべて反映している。
- decision contracts が次の実装ステップに十分な粒度で明示されている。
- statuses と links が最新である。
- 実装に効くルールが record にだけ残っていない。