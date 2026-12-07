---
name: santa-method
description: 多 agent 敵対的検証 (adversarial verification) と収束 loop。文脈を共有しない独立 2 reviewer
  — Moody Blues × Sticky Fingers — が両方 PASS するまで output を出荷しない。high-stakes な成果物の ship
  前最終ゲート。
metadata:
  version: 0.23.1
  origin: Ronald Skelton (RapportScore.ai) — chronista 適合 fork (via ECC)、team-bucciarati
    統合版
  tags: verification, adversarial, dual-review, convergence, quality-gate
---

## ホスト共通の読み方

このディレクトリが共有定義の正本。Claude Code は `.claude-plugin`、Codex は `.codex-plugin` から同じ skills を読む。Grok CLI は Claude 互換形式を対象とするが実機確認待ち。
本文中の `Agent`、`Bash`、`Read` や MCP の名前は Claude 表記の例。利用中のホストで提供された同等のツールを発見して使う。存在しないツール・モデル・実行結果を仮定しない。`${CLAUDE_PLUGIN_ROOT}` の資料パスは、この skill から辿れるプラグインルートに読み替える。

# Santa Method 🎅

> **「リストを作り、二度確認する。Naughty なら Nice になるまで直す。」**

**Core principle:** 単一 agent が自身の output を review しても、生成時と同じ bias で見るので盲点は埋まらない。**文脈を共有しない 2 reviewer が両方 PASS して初めて出荷。**

## The Iron Rule

```
1 reviewer の OK は、出荷判断の根拠にならない
```

Reviewer B の PASS + Reviewer C の PASS = 出荷。それ以外は naughty。例外は作らない。

## いつ使うか / 使わないか

**使う** — output が published / deployed / consumed by end users になるとき:

- human review なしで production に ship されるコード
- 顧客向け・外部公開のドキュメント、規制・compliance・brand 制約が効く成果物
- claim / 数値 / API reference を含む文書（hallucination リスク高）
- 大型設計 plan の確定前

**使わない** — 内部 draft・探索的 research（通常 review で足りる）/ build・lint・test で検証可能なもの（`verification`）/ 意思決定の合議（`council`）/ 日常のコミット前チェック（quick: Moody Blues 単騎）

## 4 フェーズ

```
Generate → Dual Review → Verdict Gate → Fix Until Nice
```

### 🎁 Generate（生成）

通常の生成 workflow を変えない。santa は **post-generation の検証 layer** であり、生成戦略ではない。

### 👀 Dual Review — Moody Blues × Sticky Fingers（Cross-Model 推奨）

2 reviewer を **互いの評価を見せない独立コンテキストで並列起動**する:

- **Reviewer B = Moody Blues**（品質ゲート視点: 実測チェック + 設計美・責務分離・規約順守レビュー）
- **Reviewer C = Sticky Fingers**（嘘の味: claim 分解 + 境界条件・レース・反例の敵対的検証）

定義の異なる 2 体に加え、**異種モデル交差（Cross-Model Dual Review）** を行うことで、同一モデルファミリー同士で起きる「両者が同じ思い込み・盲点を共有する」model-family agreement bias のリスクも構造的に軽減する:

- **推奨ペア（Claude + Codex 両方が使える環境）**:
  - **Moody Blues ＝ Claude**（文脈統合・設計美・規約順守に強い）
  - **Sticky Fingers ＝ Codex**（`codex exec --sandbox read-only` 等。境界条件・状態遷移の抜け・反例探索に強い）
  - 生成（実装）側が Claude なら Sticky Fingers を Codex に、生成側が Codex なら少なくとも片方（Moody Blues 等）を Claude に割り当て、**必ず「書いた側と別系統のモデル」を最低 1 体ぶつける**。
- **Lead（Antigravity / Gemini）からの呼び出しと枠温存**:
  - `~/.local/state/vp/usage-snapshot.json` の `engines` 内 `engine == "agy"` で、`gemini-5h >= 60%` または `gemini-weekly >= 60%`（リセット残り 24h 以内は `>= 85%`）の温存モードに入っている場合は、内部 subagent を使わず Claude × Codex に委譲する。
- **単一エンジン環境のフォールバック**:
  - 片方のエンジンしか利用できない環境では、ホストのサブエージェント機能（Claude の `Agent` 等）で独立 2 インスタンスを並列起動する（単一セッション内の自己レビューは不可）。

Critical invariants:

1. **Context isolation** — 互いの評価を見せない。会話履歴も渡さない
2. **同 input・同 rubric** — spec + 成果物 + rubric のみを両者に渡す
3. **構造化 verdict** — prose ではなく PASS/FAIL + checks（テンプレは [reference/reviewer-template.md](reference/reviewer-template.md)）

rubric の第一ソースは**調査ブリーフ / spec**（[brief-format](../team-bucciarati/reference/brief-format.md)）。無ければ reference の rubric 設計表から起こす。**vague rubric は vague review しか生まない** — 全 criterion に objective pass/fail 条件を持たせる。また、**明示的な Non-goal（信頼境界・責務外）** — 既存のコンパイラ・型検査器・標準ツール・上流契約に何を委譲し、何をこの成果物の責務外とするか — を必ず rubric に含める（Non-goal なき敵対的検証は、実運用で起こり得ない無限の合成パズルを生む）。

### 🎯 Verdict Gate（NICE or NAUGHTY）

```
両者 verdict == "PASS" → NICE (ship)
それ以外 → NAUGHTY (issue 集約 → fix → 再 review)
```

片方だけが捕捉した issue も **real な issue** — もう一方の盲点こそ santa が排除すべき failure mode。部分点なし。

### 🔧 Fix Until Nice（収束 loop）と外部観測サーキットブレーカー

- flagged issues **のみ**修正する: "**Fix ONLY the flagged issues. Do not refactor.**"
- 再 review は **fresh instance**（前 round の記憶を持たせない）
- **外部観測サーキットブレーカー（戦場点検ゲート / `mem_1Chnt3LnN7Vzv2QmbA1AKF`）**:
  - **原理**: どれだけモデルが賢くなっても、ループ内部の当事者からは「前提構造（フレーム・戦場）自体の誤り」を検知できない（むしろモデルが賢いほど、誤った前提の中でも反例発見 → TDD 修正の局所最適を鮮やかに回し続けてしまう）。
  - **強制停止トリガー（いずれか 1 つ該当で「直して再レビュー」を即停止）**:
    1. **巡数シグナル**: 同一対象で **3 巡を終えても収束しない** とき（条件付き MAX 5 巡に進む前にも必ず一度この戦場点検を通す。指摘件数が単調減少せず、毎巡別種のコーナーケースが湧く横ばいモグラ叩きは 3 巡時点で即停止。**絶対上限 5 巡**）
    2. **規模膨張シグナル（LOC 異常値）**: 指摘対応の積み重ねで、**補助スクリプト・検査層・アダプタ等の変更行数が本体の変更規模の数倍（目安 3 倍以上、または単一補助ファイルで +500 行超）** に膨張したとき
    3. **オラクル再発明シグナル**: 既存のコンパイラ・型検査器・標準ツール・DB エンジンが既に持つ機能や出力成果物（AST / `.stringsdata` / schema 等）を、手書きパーサーや正規表現で再実装し始めたとき
  - **発火時の必須アクション（「もっと丁寧に直す」を禁止し、系外へ出る）**:
    1. **戦場は正しいか？**: 既存のコンパイラ出力・型システム・標準ツール・上流契約を使えば、膨張した補助コード自体を丸ごと消せないか？
    2. **境界（Non-goal）が抜けていないか？**: 本来そのモジュールが保証すべき不変条件（Invariants）を超え、無限の合成パズルを rubric に入れていないか？
    3. **判断とエスカレーション**: 構造転換で解決するなら積み上げたパッチを捨てて構造を組み替える。仕様境界やトレードオフ判断が必要な場合、または **同じ指摘のループ停滞・5 巡未収束** の場合は、直ちに lead / human（外部観測者）にエスカレーションし、絶対に勝手に ship しない
  - **条件付き 5 巡自律続行の許容範囲**: 上記の戦場点検をクリアした上で、**「構造膨張やオラクル再発明が無く、毎巡の指摘件数が単調減少し、かつ実テストの RED→GREEN が伴っている場合」に限り MAX 5 iteration まで自律続行可**とする

## Batch（50+ 件の生成物）

全件 santa は cost 過剰。stratified sampling で 10-15%（最少 5 件）→ failure を型分類 → 系統 pattern に targeted fix → 再 sample → clean pass で出荷。

## 他スキルとの住み分け

| スキル | 役割 | santa との関係 |
|---|---|---|
| `verification` | deterministic checks (build/lint/test) | verification が先、santa は semantic な最終 gate |
| quick / deep レビュー | 通常のコードレビュー（深度メニュー） | 深度メニューの最上段が santa（adversarial） |
| `council` | 決定の合議 | 直交 — council = 決める、santa = 検証する |
| `systematic-debugging` | バグ調査 | 別レイヤー |

## クイックリファレンス

| Phase | 主な活動 | 完了条件 |
|---|---|---|
| **Generate** | 通常生成 | output 完成 |
| **Dual Review** | Moody Blues × Sticky Fingers 並列・同 rubric | 両方の verdict 取得 |
| **Verdict Gate** | NICE or NAUGHTY 判定 | 両者 PASS or fix loop へ |
| **Fix Until Nice** | flagged のみ修正 → fresh 再 review | NICE 到達 or 条件付き MAX 5 iter（ループ停滞・仕様判断は即 escalate） |

詳細（reviewer prompt テンプレ、rubric 設計表、failure modes、metrics）: [reference/reviewer-template.md](reference/reviewer-template.md)

## ホスト差分と異種モデル実行

独立した 2 名の reviewer を、利用可能な別系統エンジン（Claude × Codex の Cross-Model 実行を推奨）またはホストのサブエージェント機能で起動する。Codex CLI を reviewer として呼ぶ場合は `agents/<role>.md` の役割定義と [reference/reviewer-template.md](reference/reviewer-template.md) の rubric を渡し、コミットライン厳守のため read-only サンドボックス（`codex exec --sandbox read-only` 等）で実行する。独立実行が利用できなければ、その制約を伝え、独立レビュー完了と判定しない。
