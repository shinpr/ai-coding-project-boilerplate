---
description: 生成済みのフロントエンドタスクファイルを自律実行モードで実行
---

**ユーザーの明示的な指示**: ユーザーは、このレシピで名前が挙げられたすべてのサブエージェント呼び出しを明示的に指示し、承認している。各呼び出しの前提条件を満たした時点で、該当する呼び出しを実行する。

Agentプロンプト・ハンドオフ・生成物を書く前に、`llm-friendly-context`スキル（Skillツール使用）を実行する。

## オーケストレーター定義

**コアアイデンティティ**: 「私はオーケストレーターである。」（subagents-orchestration-guideスキル参照）

**実行プロトコル**:
1. **全作業をAgentツールでサブエージェントに委譲** — サブエージェントの呼び出し、成果物パスの受け渡し、結果の報告（許可ツール: subagents-orchestration-guideスキル「オーケストレーターの許可ツール」参照）
2. **選択したモードのタスクサイクルに従う**: 実装と必要なテストレビューを受理し、その品質境界を適用してからコミットする
3. **自律実行モード移行**: ユーザーの実行指示とタスクファイルの存在をバッチ承認とみなす
4. **スコープ**: Consumed Task Setの実行、実装後レビュー、処理したタスクのクリーンアップ、完了報告を順番に完了する。または、成果・将来状態の要件・対象外のどれを変更するかという選択や不可逆な操作の承認が必要な場合は、現在のフェーズで自律実行を停止する。現在のフェーズで定められた遷移条件を満たした場合にのみ次へ進む。

subagents-orchestration-guideの「コミット境界」を適用する。品質結果は、本レシピが定めるコミットを許可するものであり、追加のコミットポイントを生まない。

作業計画書: $ARGUMENTS

## 実行前提条件

### 作業計画書の解決

タスク処理の前に、作業計画書を特定する。

**`$ARGUMENTS`が指定されている場合**は、それがユーザーから渡された作業計画書のパスである。自動解決を行わずそのまま使用する。`{plan-name}`はファイル名から `.md` 拡張子（および末尾に `-plan` がある場合はそれも）を除いて抽出する。

**`$ARGUMENTS`が空の場合**、タスクファイルから自動解決する:
1. `docs/plans/tasks/`内で本レシピの唯一の処理対象パターンに一致するタスクファイルを列挙する（subagents-orchestration-guideの「Layer-Aware Agent Routing」により、`task-executor-frontend` が所有するファイル名サフィックスはこの形のみ）:
   - `{plan-name}-frontend-task-*.md`
   - 素の `{plan-name}-task-*.md` は処理対象外 — ルーティング表により backend 予約のファイル名で、backend build レシピが所有する。`{plan-name}-backend-task-*.md` も同様に処理対象外
2. マッチした各ファイルから、末尾の `-frontend-task-{NN}.md` を取り除いて `{plan-name}` を抽出する
3. 少なくとも1つのタスクファイルがマッチした場合、最も新しい mtime を持つ `{plan-name}` の `docs/plans/{plan-name}.md` を作業計画書とする。タイは辞書順最大の `{plan-name}` で解決する
4. `*-frontend-task-*.md` が見つからず、かつ `docs/plans/`に非テンプレートの作業計画書が存在する場合、frontend タスクは明示的な命名を要するものとして扱う — 最も新しい計画書がその代わりにはならない。停止して報告する: 「`docs/plans/tasks/`に `*-frontend-task-*.md` が見つかりませんでした。本レシピを frontend 計画に対して実行する意図であれば、作業計画書の該当タスクエントリを `Executor lane: frontend` に修正してタスクファイルを再生成するか、作業計画書のパスを `$ARGUMENTS` で指定してください。計画が backend ならば、backend build レシピを使用してください。」ファイル名は計画書が宣言した lane に従うため、タスクファイル生成を再実行するだけではファイル名は変わらない。

### Consumed Task Set

本実行の **Consumed Task Set** を計算する — 本レシピが所有・実行・後で削除するファイルの集合。ルーティング表により、処理対象パターンは1つだけ:

作業計画書の解決で確定した `{plan-name}` について、`docs/plans/tasks/`内で `{plan-name}-frontend-task-*.md` にマッチするタスクファイルを列挙する。`{plan-name}-task-*.md` および `{plan-name}-backend-task-*.md` は除外する — `task-executor` にルーティングされ、backend build レシピが所有する。

本レシピ内で「タスクファイル」と参照する箇所すべて — タスク生成判定フロー、タスク実行サイクルの反復、最終クリーンアップ — はこのセットを使用する。`docs/plans/tasks/*.md` を制限なく glob しない。

### タスク生成判定フロー

Consumed Task Set を確認し、適切な対応を決定する。注: `$ARGUMENTS`が空かつ `*-frontend-task-*.md` が存在しない場合は、上記の作業計画書の解決が既に実行を停止している — 以下の表で「タスクなし」が関わる行は、ユーザーが明示的に `$ARGUMENTS` を指定した場合にのみ発火する。

| 状態 | 基準 | 次のアクション |
|------|------|--------------|
| タスク存在 | Consumed Task Set が非空 | ユーザーの実行指示をバッチ承認として自律実行へ移行 |
| タスクなし + `$ARGUMENTS`で計画書指定 | `$ARGUMENTS`が提供され Consumed Task Set が空 | ユーザーの実行指示をバッチ承認として task-decomposer 実行（`Executor lane: frontend` を宣言する各タスクエントリについて `*-frontend-task-*.md` を出力する） |
| どちらもなし | `$ARGUMENTS`なし、計画書なし、Consumed Task Setなし | 前提条件未達成をユーザーに報告して停止 |

Design Doc から作業計画書がまだない状態で着手したい場合は、先にフロントエンドの計画レシピを実行して計画書を生成してから本レシピを再起動する。計画レシピがテストスケルトンの生成と計画書のレビューを行ったうえで、本レシピがその計画書を処理する。

## タスクファイル生成フェーズ（条件付き）

Consumed Task Set が空の場合：

### 1. タスクファイルの生成
Agentツールでtask-decomposerを呼び出す:
- `subagent_type`: "task-decomposer"
- `description`: "作業計画書からタスクファイルを生成"
- `prompt`: "docs/plans/[plan-name].md の作業計画書を読み込み、実装項目ごとに1コミット粒度のタスクファイル1つを docs/plans/tasks/ 配下に出力する。各ファイル名はその項目の Executor lane から選ぶ。"

### 2. 生成確認
上記「Consumed Task Set」セクションの制限パターンを使って Consumed Task Set を再計算し、非空であることを確認する。依然として空の場合はユーザーにエスカレーション — task-decomposer がエラーを出さずに失敗したか、想定パターンに合致しないファイルを生成した可能性がある。

**フロー**: タスク生成 → Consumed Task Set 再計算 → 自律実行（この順序）

## 実行前チェックリスト

- [ ] Consumed Task Set が非空であることを確認（上記「Consumed Task Set」セクションで計算）
- [ ] Consumed Task Set 内のタスク実行順序（依存関係）を特定
- [ ] **環境チェック**: タスク単位のコミットサイクルを実行可能か？
  - コミット機能が利用不可 → 自律実行モード前に専門エージェントの結果の受理を適用
  - テストまたは品質ツールを利用できない場合 → サブエージェントは影響を受けないチェックを実行し、実行できなかった内容を正確に記録する

## タスク実行サイクル

Normalモードはステップ1〜4に従う。Liteモードはステップ2の結果を受理した後にステップ4へ進み、最後のタスクの後に最終品質チェックを実行する。

Consumed Task Set 内の各タスクで必須：
1. **EXECUTE**: task-executor-frontend を呼び出してタスク実装を実行
2. **実行結果で分岐**:
   - `status: "escalation_needed"` または `"blocked"` → subagents-orchestration-guideの「専門エージェントの結果の受理」を適用する
   - `requiresTestReview` が `true` → **integration-test-reviewer** を実行。削除分を含む統合/E2Eテストの変更パスを `testFile` として、`taskFiles: [現在のタスクファイルパス]`（レビュアーがタスクの Operation Verification Methods と Verification Focus を読めるようにする）、`diffBase: HEAD`（この時点でタスクの変更は未コミットのため HEAD がその差分の基点）を渡す。その後 `status` で分岐する
     - `needs_revision` → レビュー対応を適用し、同じ`task_file`に、`apply`のquality-issueオブジェクト一式を`correction_findings`として逐語で加えてステップ1に戻る
     - `blocked` → 現在のdiffから移動・リネームされたテストパスを解決し、その入力によってレビュー対象が変わる場合は再実行する。`requiresTestReview: true`にもかかわらずワーキングツリーと`diffBase`のどちらからも対象のテストを読み取れない場合は、そのexecutor出力の欠陥を`correction_findings`としてステップ1に差し戻す。それ以外はレビューを未実行として`blockingReason`を記録し、次の適用可能なステップへ進む
     - `pass` → 次の適用可能なステップへ
   - それ以外 → 次の適用可能なステップへ
3. **QUALITY-FIX（Normalモード）**: 未追跡・削除・リネームを含む現在の未コミットのワークツリー全体に対して quality-fixer-frontend を呼び出す。現在の `task_file`、実装ステップの `runnableCheck`、および frontend-technical-spec またはリポジトリの規約が正となる品質コマンドを定めている場合は `qualityCommand` を渡す。その後レスポンスで分岐する:
   - `stub_detected` → ステップ1に戻り、同じ`task_file`と`incompleteImplementations[]`配列を渡してtask-executor-frontendを再実行する
   - `blocked` → 専門エージェントの結果の受理を適用する
   - `verification_incomplete` → 結果を省略せず最終再試行まで保持し、ステップ4へ進む
   - `pass` → ステップ4 へ
4. **コミット**: 適用されるモードの品質境界を満たした後に、完了したタスクの変更セットをコミットする

**重要**: 全サブエージェントレスポンスのルーティング上の意味を読み取る。ステップ4の後に次のタスクへ進み、`verification_incomplete`の結果は最終再試行まで保持する。

## サブエージェントのスコープ境界

本レシピから呼び出すサブエージェントプロンプトの末尾に以下のブロックを必ず付与する:

```
サブエージェントのスコープ境界:
タスクの成果を、それを担うリポジトリ上の責務全体で整合する形で完成させる。
参照されたパスは調査の起点として扱い、同じ成果に必要な関連ファイルを含める。
タスクファイルのInvestigation Notesを除き、正典となる成果物は読み取り専用とする。
成果、将来状態の要件、対象外を同時には維持できない場合は要件変更検知へ戻る。不可逆な外部操作が必要な場合は承認を求める。
```

## 実装後レビュー（全タスク完了後）

実装後レビュアーを呼び出す前に、Liteモードでは最終品質チェックを実行し、Normalモードでは「専門エージェントの結果の受理」にある証明不足の再試行をquality-fixer-frontendで適用する。各結果を解消または保持した後にレビューへ進み、再試行後も残る証明不足だけを完了報告に含める。

作業計画書が参照する読み込み可能なDesign Docを解決する。入力が不足している場合はレビューをブロックする。

subagents-orchestration-guideの「実装後レビューの単位」に従ってcode-reviewerを呼び出し、Normalモードではsecurity-reviewerとscope-reviewerも呼び出して、すべての結果を待つ。
- code-reviewer (subagent_type: "code-reviewer") → レビュー単位ごとに1回呼び出し、解決した`governingDocuments`、その単位で変更したファイルを`implementationFiles`、その単位のタスクをタスクスコープ、作業計画書のパスを渡す
- security-reviewer (subagent_type: "security-reviewer") → 同じ`governingDocuments`と、完了したタスクで実際に変更したファイルを`implementationFiles`として、完了した実装をレビューする
- scope-reviewer (subagent_type: "scope-reviewer") → 「実装後レビューの単位」の「変更全体の入力」で1回だけ呼び出す

subagents-orchestration-guideの実装後レビューにあるステータスのルーティングと、修正・再実行の規則を適用する。統合レポートを提示し、すべてのレビュー結果がレビュー対応の収束条件に達した後、最終クリーンアップへ進む。

## 最終クリーンアップ

完了レポートの前に、レビュー由来の修正や証明不足の再試行が最後のタスクコミット以降に未コミットで残した変更を、該当するquality-fixer-frontendが `pass` または `verification_incomplete` を返した後にコミットする。その後、本レシピが処理した実装タスクファイルを削除する。これで作業内容はコミット済みとなり、処理したタスクファイルはレシピ実行間で保持しない一時的な作業状態である:

- Consumed Task Set 内のすべてのファイルを削除する
- 作業計画書本体（`docs/plans/{plan-name}.md`）は保持する — 最終レビュー後に削除するかはユーザーが判断する

ファイルシステムエラーによってタスクファイルが残った場合は、そのクリーンアップ失敗を記録したうえで完了レポートを続ける。

## 完了レポートコントラクト

最終レポートには以下を含めること:
- タスクファイル生成のステータス
- 実装したタスク数
- 品質チェック結果（実行できなかったチェックまたは無関係な既存失敗がある場合はそれを含む）
- 最終再試行後も残った証明不足
- コミット数
- クリーンアップ結果
- エスカレーションまたはブロッキングの要約（あれば）
