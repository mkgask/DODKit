# DODKit

[English](../../README.md) | [日本語版](README.md)

> **アルファ版ソフトウェアです。** DODKit は開発初期段階にあります。不具合や破壊的変更が含まれる可能性があります。使用は自己責任でお願いします。

DODKit は Decision Oriented Development（DOD）を軽量に運用するためのツールキットです。
現在有効な決定事項を明示し、決定の履歴と現在の拘束条件を分離し、再利用可能な Copilot、Cursor、またはユーザーが明示的に Grok へ提供するためのカスタマイズアセットをワークスペースへ導入できる実践的な構成を提供します。

## インストール

インストーラーはリポジトリルートの `install.sh` です。
GitHub Copilot、Cursor、およびユーザーが明示的に利用する Grok のワークスペース convention に対応しており、現在のワークスペースディレクトリへ DOD アセットを導入します。

インストール/コピーされるアセット:
- 両ターゲット共通:
	- `.dodkit/templates/discussion-record.md`
	- `DECISIONS.yml`（存在しない場合のみ導入。既存ファイルは `--overwrite yes` 指定時でも保護されます）
- `copilot` 向け:
	- `.github/agents/dod.agent.md`
	- `.github/skills/discussion/SKILL.md`
	- `.github/skills/discussion-validation/SKILL.md`
	- `.github/skills/decision-promotion/SKILL.md`
	- `.github/skills/implementation/SKILL.md`
	- `.github/skills/implementation-validation/SKILL.md`
- `cursor` 向け:
	- `.cursor/rules/dod-implementation-agent.mdc`
	- `.cursor/rules/discussion.mdc`
	- `.cursor/rules/discussion-validation.mdc`
	- `.cursor/rules/decision-promotion.mdc`
	- `.cursor/rules/implementation.mdc`
	- `.cursor/rules/implementation-validation.mdc`
- `grok` 向け:
	- `.grok/dod.agent.md`
	- `.grok/discussion.skill.md`
	- `.grok/discussion-validation.skill.md`
	- `.grok/decision-promotion.skill.md`
	- `.grok/implementation.skill.md`
	- `.grok/implementation-validation.skill.md`

`.grok` ディレクトリは、ユーザーが Grok に明示的に提供するファイルのためのワークスペース convention です。公式の Grok 自動 discovery path ではありません。

再インストール時は、選択したターゲットのマニフェストに宣言されたファイルを管理対象として扱い、同一内容のファイルは変更しません。`--overwrite` を省略した場合、対話端末では `Overwrite this file? [y/n/A] (A = all remaining files):` と確認し、Enter、`A`、`a` は現在のファイルを許可したうえで、以降の変更済み管理対象を追加確認なしで上書きします。`y` は現在のファイルだけを許可し、`n` は現在のファイルを保持します。`--overwrite yes` は確認なしで変更済み管理対象を上書きし、`--overwrite no` は確認なしで保持します。既定の ask ポリシーで利用可能な端末がない場合は、変更済み管理対象を自動更新します。agent と skill files も管理対象のため、それらへのローカル編集は現在のテンプレートで置き換えられる可能性があります。`DECISIONS.yml` だけは例外で、プロジェクトデータとして扱い、`--overwrite yes` や `A` の指定時も上書きしません。

### curl でインストール

```bash
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash
```

### wget でインストール

```bash
wget -qO- https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash
```

### インストーラーの任意引数

```bash
# 既定の Copilot ではなく Cursor 向けアセットを導入
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash -s -- cursor

# ユーザーが Grok に明示的に提供するアセットを導入
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash -s -- grok

# 確認を省略して変更済み管理対象ファイルを上書き
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash -s -- cursor --overwrite yes

# 確認を省略して変更済み管理対象ファイルを保持
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash -s -- cursor --overwrite no
```

## DOD とは

Decision Oriented Development（DOD）は、決定事項を持続可能に蓄積し続けることを中心に据えた軽量な開発手法です。

詳細仕様は [DOD.md](DOD.md) を参照してください。

### DODKit の責務範囲

DODKit は、DOD の決定、議論、実装、検証のワークフローを管理します。リポジトリのソース管理ライフサイクルを定義したり、変更をどのように分離・伝播するかを選択したりはしません。

ブランチ、commit、公開、merge、rebase、レビューの方針は、開発環境設定や `AGENTS.md` などのプロジェクト固有の開発指示に属します。DOD エージェントは現在のリポジトリ状態を維持し、ユーザーが明示的に依頼した場合、またはプロジェクト固有の指示が許可している場合を除き、これらの操作を実行しません。ソース管理操作を実行した場合は、その操作と、その結果のリポジトリ識別情報または状態を報告します。

必要であれば、プロジェクトの有効な決定にソース管理要件を含めてください。DODKit は、適用されるプロジェクト指示とあわせて、それらに従います。

### 中核となる考え方

- `DECISIONS.yml` は、現在有効な決定事項と実装拘束条件の正本入口。
- `.dodkit/records/{discussion-id}.md` は、背景・調査・トレードオフ・代替案などの不変な議論履歴に対する DODKit の既定配置。適用対象を所有する `DECISIONS.yml` と同じ階層に置き、明示的な決定 `link` で別パスを使うこともできる。

この分離により、必要なときは議論の全体像を参照しつつ、普段は過去履歴を広く読み直さずに次の決定を進めやすくなります。

### 決定ファイルの拡張

小規模プロジェクトでは、すべての有効な決定を `DECISIONS.yml` に置けます。カテゴリが増えたら、root ファイルから任意の manifest で同一プロジェクトのシャードを明示列挙できます。

```yaml
version: "1.0"
decision_files:
  - .dodkit/decisions/DECISIONS.feature.yml
  - .dodkit/decisions/DECISIONS.infrastructure.yml
decisions:
  # 横断的なプロジェクト決定はここに置く。
```

1つのシャードが走査しにくくなったら、`DECISIONS.feature.profile.yml` のようにより具体的な名前へ分割できます。少数なら所有する `DECISIONS.yml` の隣に置き、ファイル群が増えたら `.dodkit/decisions/` を任意の集約先として使えます。DODKit は `DECISIONS.yml` に明示列挙されたパスだけを読み、ファイル名やディレクトリ構成から glob や推測を行いません。列挙されたファイルは1つのプロジェクト全体の決定集合を構成するため、全ファイルが存在し、decision ID はファイル間でも一意である必要があります。横断的な決定は root ファイル、カテゴリ固有の決定はその関心を所有する shard に置きます。追加のディレクトリスコープ決定は別の挙動であり、明示的なプロジェクト決定を必要とします。

### 強み、限界、適した用途

DOD は最終的に責任を取るのは人間という発想に基づく人間主導の手法です。人間が細かな決定を下し、AI は共有された決定事項に基づく調査、実装、検証を支援します。

- **強み:** 現在の拘束条件とその理由を分離し、長期開発の継続性を高め、人間と AI が同じ実装基準を共有できます。
- **弱み:** 意識的な決定・履歴管理が必要で、軽微な変更には重くなりやすく、最終的な品質は人間の判断力に依存します。
- **得意:** 継続的なプロダクト開発、変化する API やデータモデル、複数成果物にまたがる変更、文脈の引き継ぎが必要な協同開発。
- **不得意:** 使い捨ての実験、一回限りのスクリプト、探索性の高い作業、即時性が必要なインシデントの一次対応。
- **適用推奨:** 長期運用する SaaS・業務アプリ、SDK・ライブラリ、OSS、インフラ・CI/CD ツール、AI 支援を継続利用するリポジトリ。
- **総合評価:** 人間による多数の小さな決定を一貫させる継続開発に強く、短期かつ低リスクな作業には意図的に不向きです。
