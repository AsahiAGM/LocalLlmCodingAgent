# LLCA — First End-to-End Trial Findings

**Request ID:** REQ-20261211-001  
**Subject:** README.md Creation  
**Date:** 2026-12-11  
**Status:** Trial Completed / Findings Consolidated  
**Purpose:** Record operational observations and identify improvements for future Runtime and workflow design.

---

# 1. Trial Overview

今回の試運転では、ルートディレクトリのREADME.mdを作成するという1つのRequestを、PM、DD/PD、Review、Debugger/Testerなどの役割分担によって完遂した。

## 1.1 Execution Structure

- Request: 1
- Plan: 1
- Task: 5

| Task ID | Purpose |
|---|---|
| TASK-01 | Repository and Documentation Investigation |
| TASK-02 | README Draft Creation |
| TASK-03 | Independent Review |
| TASK-04 | README Verification |
| TASK-05 | Revision and Finalization |

READMEを1つ作成するだけのRequestであっても、調査・作成・独立レビュー・検証・最終修正という5つのTaskに分割された。

これは品質管理上の利点がある一方、成果物の規模に対して管理プロセスが大きくなる可能性も示している。

# 2. Trial Findings

## 2.1 Plan and Task Decomposition

**Observation**

1つのRequestから1つのPlanが作成され、そのPlanから5つのTaskが生成された。

**Finding**

Task分割によって各作業の責任と検証範囲を明確にできた。一方、READMEのような比較的小さな成果物に対して5つのTaskを実行することが、常に適切とは限らない。

**Proposed Improvement**

- Task数を固定しない。
- 作業の複雑性、リスク、独立検証の必要性に基づいて分割する。
- Taskを分割することによる品質上の利点と、管理・引き継ぎコストを比較する。
- 独立レビューや検証を省略する場合は、その判断とリスクを記録する。

ただし、Task数を減らすこと自体を目的にしない。品質保証に必要な工程は維持する。

## 2.2 PM-DD/PD Review Iterations

**Observation**

PMとDD/PDの間では、各Taskについて平均して約3往復のやり取りが発生した。

初回の草案提出だけで承認に至らず、修正・再提出が必要になる点は、人間同士の業務と大きく変わらない。

**Finding A — Draft Quality**

初回生成だけで完成することを前提にしたWorkflowは現実的ではない。

レビューと修正の反復を通常の処理として設計する必要がある。

**Finding B — PM Specification Compliance**

一方、より重大な問題として、ドキュメントで規定されている項目を承認担当のPM自身が誤認・見落とすケースが確認された。

これはDD/PDの生成品質だけの問題ではない。

PMもLLMである以上、規定を参照していても、必須項目の見落としや誤った判断が発生する。

**Proposed Improvement**

- PMの承認処理にも機械的Validatorを適用する。
- 必須項目、テンプレート準拠、参照整合性、StatusなどをPMの判断に依存させない。
- PMは機械的検証を通過した成果物について、意味的な妥当性を審査する。
- レビューの反復は許容するが、修正理由・未解決事項・承認条件を記録する。
- 同一指摘の反復や解決不能な意見対立について、上位判断へのエスカレーション条件を定義する。

## 2.3 TaskDefinition and TaskAssignment Lifecycle

**Observation**

DD/PDがTaskDefinitionを作成した後、PMによる確定処理で再び全文生成が始まり、保存先も変更される事象が発生した。

また、TaskAssignmentを生成するたびに、既存テンプレートと微妙に異なる構造が出力された。

**Finding A — Intermediate Artifacts**

TaskDefinitionは正式Assignmentを作成するための中間生成物として扱う方が自然である。

TaskDefinitionを恒久的なプロジェクト成果物として保存し続ける必要性は低い。

**Finding B — Artifact Lifecycle**

TaskDefinitionからTaskAssignmentへの移行手順が不明確だと、再生成、保存先の変更、内容の不必要な変更が発生する。

**Proposed Improvement**

- TaskDefinitionは原則Temporary Artifactとする。
- TaskAssignmentはPM確定後の正式成果物として永続保存する。
- TaskDefinitionからTaskAssignmentへの内容継承と変更履歴を明確にする。
- TaskDefinitionのRevisionやSource Referenceを必要に応じてAssignmentに記録する。
- 正式化時にLLMがAssignment全体を再生成するのではなく、確定データをRendererに渡して生成する方式を検討する。

## 2.4 File Naming and Storage Rules

**Observation**

保存先やファイル名が明確に固定されていないため、エージェントが命名・配置を推論し、規定と異なる場所に保存する事象が発生した。

また、TaskDefinitionとTaskAssignmentの保存先が混同された。

**Finding**

ファイル名・保存先・更新方法をLLMに推論させる必要はない。

これらは決定論的な規則として定義できる。

**Proposed Improvement**

- TaskDefinitionの一時保存先を定義する。
- Formal TaskAssignmentの保存先を定義する。
- ファイル名の命名規則を固定する。
- Revisionの管理方法を定義する。
- 既存ファイルの更新と新規作成の条件を明確にする。
- Rendererが規則に従ってファイルを生成する。

## 2.5 Template Compliance and Mechanical Validation

**Observation**

同じTaskAssignmentテンプレートを参照していても、生成結果には項目名、項目順序、必須フィールド、追加フィールドなどの揺れが発生した。

**Finding**

LLMへの指示だけで文書構造の統一を保証することは困難である。

これはモデルの性能向上だけで解決するべき問題ではない。

**Proposed Improvement**

生成と検証を分離する。

1. Providerが構造化データを生成する。
2. Rendererが正規テンプレートに従ってMarkdownを生成する。
3. Validatorが必須項目・型・値・参照・状態・保存先などを検証する。
4. PMが意味的な妥当性を審査する。

Validatorで検証可能な項目はLLMの判断に依存させない。

特に、正式登録や実行許可の前提条件としてValidatorの合格を要求する設計を検討する。

## 2.6 Status Management and Manual Operations

**Observation**

Taskの状態管理そのものは有用だったが、手動運用では状態遷移のたびに以下の作業が必要だった。

- AssignmentのMarkdown編集
- Git commit
- Push
- PMによる再確認
- 次の状態への更新

この処理が繰り返され、進行管理に対して過剰な手作業が発生した。

**Finding**

Status管理の仕様と、Statusを文書へ反映する作業は分離すべきである。

状態遷移条件や権限は必要だが、Markdownの手動編集やPushは現環境特有の暫定的な運用である。

**Proposed Improvement**

将来のRuntimeでは以下を自動化する。

- Statusの更新
- 状態遷移条件の検証
- Assignmentへの状態反映
- 登録確認
- 次のTaskへのハンドオフ

LLMに状態変更を文章として指示させるのではなく、Tool CallingによってRuntimeの状態管理機能を呼び出す。

Runtimeが状態遷移を管理し、LLMは必要な判断と承認要求に集中する。

## 2.7 Repository State and Commit Verification

**Observation A — Baseline Identification**

DD/PDが作業開始時に `git log -1` の結果を共有することで、対象Repository・Branch・Baseline Commit SHAを明確にできた。

ただし、`git log -1` だけではWorking Treeの状態や変更内容は確認できない。

**Observation B — Commit Verification**

DD/PDは最終作業の確認に以下を要求した。

```powershell
git show --format= --stat HEAD
git status --short
git show --format= HEAD -- README.md
```

これにより、コミットの存在だけでなく、変更ファイル・実際の差分・未コミット変更を確認できる。

**Observation C — Final Commit SHA**

最終変更を反映したCommit SHAを、その最終報告書自身に含めようとすると、報告書の更新・コミットによってHEADが変わるため、自己参照的な問題が発生する。

最終成果物と、その成果物を含むコミットのSHAを同じ確定処理の中で相互に固定しようとすると、いたちごっこになる。

**Proposed Improvement**

- Task開始時のBaseline Commit SHAはTask Assignmentに記録する。
- 作業者は変更ファイル一覧、差分、Working Treeの状態を報告する。
- RuntimeはGitの実データを取得し、Assignmentの変更範囲と照合する。
- 最終的な実装成果物を確定した後、Final Commit SHAをユーザーが直接記入する運用を採用する。

なお、ここでいうFinal Commit SHAは、最終的な実装内容を含むコミットを指すものとする。Finalization Report自体を含む最終HEADと混同しないよう、記録対象を明示する。

## 2.8 Mechanical Repository Validation

**Observation**

今回のGit確認では、変更対象がREADME.mdのみであること、既存の報告書を変更していないこと、Working Treeに未コミット変更がないことなどを確認する必要があった。

**Finding**

Gitの実データから取得できる情報を、LLMに毎回読み取らせて判断させる必要はない。

**Proposed Improvement**

Runtimeに以下の検証機能を設ける。

- Baseline Commit SHAの保持
- Current HEADの取得
- Commit metadataの取得
- Changed filesの取得
- Diffの取得
- Working Treeの確認
- Assignmentで許可された変更範囲との照合

機械的に判定できる条件はValidatorが処理し、内容の意味的な妥当性のみLLMが審査する。

## 2.9 Evidence and Report Management

**Observation**

試運転中に、報告書・調査結果・Task Draftなどの保存場所や受け渡し方法が明確でないケースが発生した。

また、会話内で作成された成果物の全文をPMが参照できず、ユーザーに再提示を求めるケースもあった。

**Finding**

成果物の永続保存、参照、受け渡し、Revision管理はWorkflowの重要な要素である。

会話コンテキストに依存する運用は、長期的な自動化に適さない。

**Proposed Improvement**

- Request、Plan、Task、Assignment、Reportsの保存規則を定義する。
- 各成果物に一意のIDとRevisionを付与する。
- エージェント間の受け渡しでは全文ではなく、Artifact ID・Revision・保存先・状態・参照情報を利用する。
- 必要な成果物をRuntimeが取得できる仕組みを設ける。
- 読み込み失敗やRevision不一致の場合は、推測で処理を継続せず停止・報告する。
- Evidenceと正式な成果物の区別を定義する。

## 2.10 Independent Re-verification

**Observation**

TASK-05でREADMEを修正した際、TASK-03のReviewとTASK-04のVerificationが実施した内容を、そのまま最終版の品質保証として扱うことはできないという問題が確認された。

修正後の自己確認と、独立した再レビュー・再検証は異なる。

**Finding**

後続Taskによる修正が、過去のReview・Verification結果を無条件に引き継ぐことはできない。

**Proposed Improvement**

- 修正範囲と影響を評価する。
- 変更内容に応じて必要な再レビュー・再検証を判断する。
- 自己確認と独立検証を区別する。
- PMが再検証の必要性と範囲を決定する。
- Finalization時に、どの検証結果が最終版に対して有効なのか記録する。

## 2.11 Investigation Scope and Deliverable Separation

**Observation**

調査Taskでは、対象範囲を超えた関連問題やドキュメント上の不整合が見つかることがあった。

また、複数の報告書・成果物の役割が重複する可能性も確認された。

**Proposed Improvement**

- Taskごとに調査対象・深度・終了条件を定義する。
- 範囲外の問題は記録してPMに報告するが、許可なく解決作業に着手しない。
- Deliverableごとに目的・受領者・責任者を明確にする。
- 同じ情報を複数の文書に重複記載する場合は、正本と参照先を明確にする。

---

# 3. Cross-Cutting Design Principles

今回の試運転で得られた知見を、システム全体の設計原則として整理する。

## 3.1 LLM Responsibility vs Runtime Responsibility

| LLM | Runtime |
|---|---|
| 要求の解釈 | ID管理 |
| Planの提案 | ファイル保存 |
| Taskの技術的分解 | 命名規則の適用 |
| 内容の生成 | Renderer |
| 意味的なレビュー | Schema Validation |
| 技術的な判断 | Status Management |
| 不確実性の報告 | Git操作 |
| 承認判断の提案 | Permission Enforcement |

LLMに任せる必要のない決定論的処理はRuntimeに移す。

## 3.2 Policy vs Enforcement

ドキュメントは、何を許可し、何を禁止し、どの条件で状態を遷移できるかを定義する。

Runtimeは、その規則を機械的に強制する。

LLMが規則を理解・遵守することだけを前提にしない。

## 3.3 Artifact vs State

成果物の内容とWorkflowの状態情報を論理的に分離する。

TaskAssignmentの本文をLLMが生成した後、Status変更のたびに全文を再生成する必要はない。

Runtimeが状態を管理し、必要な状態情報を成果物へ反映する。

## 3.4 Quality Assurance vs Administrative Overhead

品質保証に必要な確認と、現在の手動運用によって発生している事務的な作業を区別する。

将来の自動化では、承認条件や証拠の要件を維持しつつ、手動での転記・保存・Push・再提出を削減する。

---

# 4. Prioritized Improvement Candidates

以下は今回の試運転から抽出した改善候補であり、正式な仕様変更の承認を意味しない。

| Priority | Improvement Area | Main Objective |
|---|---|---|
| P0 | RPT / Artifact Persistence | 成果物の保存・参照・Revision管理 |
| P0 | TaskDefinition / Assignment Lifecycle | 中間生成物と正式成果物の分離 |
| P0 | Template Schema / Validator | 文書構造の機械的保証 |
| P0 | Runtime Status Management | 状態更新の自動化 |
| P1 | Repository Validation | Git実データによる変更範囲の検証 |
| P1 | Evidence / Report Management | 証拠・報告書の受け渡し |
| P1 | Independent Re-verification | 修正後の品質保証 |
| P1 | PM Review Validation | PMの形式的な見落とし防止 |
| P2 | Task Decomposition Optimization | Task分割と管理コストの調整 |
| P2 | Review Iteration Management | レビュー反復・エスカレーション |
| P2 | Investigation Scope Control | 調査範囲と終了条件 |
| P2 | Manual Handoff Reduction | 手動運用の削減 |

---

# 5. Successful Behaviors to Preserve

今回の試運転では、以下の動作が有効に機能した。

- Plan承認とTask実行許可を区別した。
- TaskDefinitionとFormal TaskAssignmentを区別しようとした。
- Task RegistrationとFormal Assignmentを区別した。
- 正式割当の前に実行を開始しなかった。
- Taskごとに完了承認を実施した。
- Plan全体の完了とTask個別の完了を区別した。
- DD/PDが不明点や仕様上の不足をPMに報告した。
- ReviewとVerificationを別の役割として実行した。
- 最終変更についてGitの差分・Working Treeを確認する必要性を認識した。

これらは今後のRuntime実装でも維持すべき基本動作である。

---

# 6. Overall Assessment

今回の試運転によって、LLCAの基本的な役割分担とTask単位の進行管理が、少なくとも手動運用で一巡できることを確認した。

一方、実際の運用では以下の課題が明らかになった。

1. LLMに文書構造や保存方法まで推論させることによる不整合。
2. PM自身にも発生する仕様・テンプレートの見落とし。
3. 中間生成物と正式成果物のライフサイクルの不明確さ。
4. Status更新に伴う手動作業の冗長さ。
5. GitHub上の確認・大量の文書再読込による処理コスト。
6. 会話コンテキストに依存した成果物の受け渡し。
7. 修正後の独立した再検証の必要性。

これらの問題は、LLMのモデル性能だけを向上させても十分には解決しない。

今後の開発では、LLMに判断・生成を担当させ、決定論的な処理をRuntimeとValidatorに移す設計を優先する。

**今回の試運転の主要な結論は、LLMを中心にWorkflowを組み立てるのではなく、Runtimeを中心にWorkflowを管理し、その中でLLMを判断・生成コンポーネントとして利用する設計が必要だということである。**

本記録は試運転結果の整理であり、既存のProject Charter、Governance、Workflow Specification等を自動的に改訂するものではない。正式な変更は、別途PMレビューと承認を経て実施する。