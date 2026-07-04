> Snapshot of tochikoma-parallel-system @ fb4dcc8, generated 2026-07-05

# Tochikoma Parallel System — Architecture Map

---

## 1. DDD 層構成

| 層 | ディレクトリ | 責務 |
|---|---|---|
| **Domain** | `domain/` | システムの不変ルール。State スキーマ定義、ルーティング純粋関数、ライフサイクル判定。外部依存ゼロ |
| **Application** | `application/` | ユースケース実行。LangGraph ノード（エージェント本体）、グラフ組み立て、設定読み込み、コマンド解析、テキスト正規化 |
| **Infrastructure** | `infrastructure/` | 外部システムとのアダプタ。Discord Webhook 送信、LLM プロバイダ生成、スケジューラ、ChromaDB ベクトルストア、DuckDuckGo 検索 |
| **Presentation** | `main.py` | Discord クライアントのイベントハンドラ（`on_ready`, `on_message`）。グラフ起動、記憶読み書き、セッション管理の起点 |

### analysis/ の位置づけ

`analysis/` はいずれの層にも属さない**横断関心事（Cross-cutting Concern）層**として位置づける。Application 層の全ノードから `analysis.collector.get_collector()` 経由で参照されるが、Application 層の業務ロジックに依存しない。セッションの可観測性（評価データ収集・embedding 計算・レポート生成）を専担し、本体処理のレイテンシに影響しない設計（対話中はテキストのみ収集、embedding はセッション終了後バッチ実行）を採用している。

---

## 2. モジュール境界と依存方向

依存方向は矢印の向きで示す（逆方向の依存は存在しない）。

```
main.py (Presentation)
  │
  ├──► application/config_loader.py   ← config/agents.yaml, config/schedules.yaml を読む
  ├──► application/graph_builder.py   ← LangGraph StateGraph を組み立てる
  ├──► application/nodes.py           ← 全エージェントノード
  │      ├──► domain/state.py         ← State 型
  │      ├──► domain/routing.py       ← _detect_directive（タグ検出）
  │      ├──► infrastructure/discord_io.py
  │      ├──► infrastructure/web_search.py
  │      └──► analysis/collector.py   ← 評価データ記録
  ├──► domain/lifecycle.py            ← should_sleep, get_autonomous_query
  ├──► infrastructure/vector_store.py ← ChromaDB
  ├──► infrastructure/llm_providers.py
  ├──► infrastructure/scheduler.py
  └──► analysis/collector.py & report_generator.py
```

**禁止されている方向（現時点で存在しない依存）**:
- `domain/` → `application/` / `infrastructure/` / `analysis/`
- `infrastructure/` → `application/` / `domain/`
- `analysis/` → `application/` / `infrastructure/`

---

## 3. 主要インターフェース

### 3-1. LangGraph State（エージェント間の唯一の共有境界）

`domain/state.py:State`（TypedDict）

| フィールド | 型 | 役割 |
|---|---|---|
| `history` | `list[str]`（追記型） | 全エージェントの発話ログ。`"AgentName: text"` 形式 |
| `master_summary` | `str` | Master A の最新統合レポート。次ターン全 Worker への入力 |
| `current_b` / `current_c` | `str` | Worker B/C の直近出力。Worker C/D へのパススルー |
| `pending_slot_request` | `dict` | Slot 呼び出しの要求・応答を一時保持。`status`（SUCCESS/ERROR）を含む |
| `slot_metadata` | `list[dict]`（追記型） | 確定済み Slot 呼び出し記録（SLOT-ID、クエリ、トークン数等） |
| `system_injection` | `str` | コマンドパーサーが注入するシステム指示（`!call:claude` 等） |
| `turn_count` | `int` | 思考ループの現在周回数（上限 3 でハードカット） |
| `thinking_mode` | `str` | `"auto"` / `"budget_tokens"` 等（LLM 呼び出し時に渡す） |
| `current_trigger` | `str` | `"user"` / `"morning"` 等のトリガー種別（検索権限制御に使用） |

### 3-2. Slot（外部知性）の呼び出し契約

- **起動**: Master A が出力に `[ASK_CLAUDE]` / `[ASK_GEMINI]` / `[ASK_GROK]` タグ＋JSON ブロックを含める
- **クエリ抽出**: `application/nodes.py:_extract_slot_query` が `history[-1]` の JSON ブロックをパース
- **応答格納**: `_ask_slot` が `pending_slot_request` dict を State に返す
- **フォーマット**: `external_response_formatter` が Discord 送信・翻訳・サマリーを行い `slot_metadata` に確定

### 3-3. 外部境界

| 境界 | 実装位置 | 方向 |
|---|---|---|
| Discord (受信) | `main.py:on_message` | 外→内 |
| Discord Webhook (送信) | `infrastructure/discord_io.py:send_webhook` | 内→外 |
| LLM API (Claude/Gemini/Grok) | `infrastructure/llm_providers.py:create_llms` | 内→外 |
| ChromaDB (長期記憶) | `infrastructure/vector_store.py` | 双方向 |
| DuckDuckGo (Web検索) | `infrastructure/web_search.py:search_tool` | 内→外 |
| APScheduler (自律起動) | `infrastructure/scheduler.py:create_scheduler` | 外→内 |

---

## 4. ログ出力点

### 4-1. 構造化ログ（永続化されるもの）

#### セッション評価ログ（JSON）

- **出力先**: `evaluation_data/EVAL-{YYYYMMDDHHMMSS}-{UUID6}.json`
- **出力タイミング**: `main.py:finalize_session` 呼び出し時（グラフ実行終了後）
- **出力形式**: JSON（`analysis/collector.py:SessionCollector._save_json`）
- **収録内容**: `session_id`, `timestamp`, `trigger_type`, `input_query`, `total_turns`, `resolution_status`, `audit_count`, `turns`（Worker B/C/D 原文・Master A 原文・ルーティング決定・embedding 分散度）, `slot_invocations`（Slot 前後の Master A 出力先頭 500 文字・embedding 距離）

#### 長期記憶ログ（ChromaDB）

- **出力先**: ChromaDB（`infrastructure/vector_store.py`）
- **出力タイミング①**: `main.py:on_message` 内、グラフ実行後 — ユーザー発話と Master A 最終出力を1ドキュメントとして保存
  - 形式: `「【ID】: LOG-{date}-{uuid} 【日時】: ... 【過去の問い】: ... 【結論】: ...」`
  - メタデータ: `log_id`, `timestamp`, `target_layer`, `responsibility`, Slot メタデータ（存在する場合）
- **出力タイミング②**: `main.py:memory_consolidation_batch`（深夜 0 時バッチ）— REM 睡眠要約を保存
  - 形式: `「【ID】: REM-{date}-{uuid} 【日時】: ... 【レム睡眠 記憶統合】: ...」`

#### 短期記憶ログ（JSON ファイル）

- **出力先**: `global_memory.json`（プロセスルート）
- **収録内容**: `summary`（要約テキスト）, `history`（直近最大 4〜6 エントリ）
- **更新タイミング**: グラフ実行ごと（`main.py:save_memory`）

### 4-2. 非構造化ログ（stdout / Discord Webhook）

| 出力先 | 出力位置 | 内容 |
|---|---|---|
| stdout (`print`) | 各ノード関数 | ターン番号、エージェント起動状態、Web 検索クエリ、評価メトリクス値 |
| Discord Webhook | `infrastructure/discord_io.py:send_webhook` | 全エージェントの発話、システム通知、Web 検索通知 |

### 4-3. 記録されていない事象（構造化ログとして永続化されないもの）

| 事象 | 現状 |
|---|---|
| **Slot へのクエリ原文** | `slot_invocations[].pre_slot_master_output` は先頭 500 文字に **切り詰め** られる（`collector.py:198`）。完全な原文は残らない。`pending_slot_request.query` は `slot_metadata` に保存されるが、Master A が JSON ブロックに記載したクエリ文字列のみであり、`_extract_slot_query` のフォールバック（`!call` コマンド時）も同様 |
| **REM 消込内容** | 消込前の `history` は `global_memory.json` に最大 6 エントリしか保持されず、消込結果（REM 要約）は ChromaDB に保存されるが、**消込前の原文リストは構造化ログに残らない** |
| **self-verification の Yes/No/未解決 判定** | Master A の出力テキスト全体は `evaluation_data/*.json` の `turns[].master_a` フィールドに収録されるが、Yes/No の各判定を **個別フィールドとして抽出・構造化したログは存在しない**。判定の有無は自然言語テキストの中に埋め込まれたままである |
| `output_language` State フィールド | `external_response_formatter` が参照するが `domain/state.py:State` の TypedDict 定義に存在しない（`state.get` でデフォルト `"日本語"` を返す） |

---

## 5. self-verification 発話の生成箇所

Master A が自身の統合を検証し Yes/No/未解決を出力するフローは、以下の 3 層にまたがる。

| 役割 | パス : 識別子 | 一行説明 |
|---|---|---|
| **発話プロンプト定義** | `config/agents.yaml.example` : `agents.master_a.prompt` `[Rules]` 項 3 | 「全結論収束？」「Worker C 批判解決？」「根本的制約？」の 3 問に Yes/No で答え、全 Yes なら `[FINISH]`、いずれか No なら `[UNRESOLVED]` を出力するよう LLM に指示する |
| **発話生成・Discord 送信** | `application/nodes.py` : `master_a`（async 関数） | LLM に上記プロンプトを送り、返答（Yes/No 記述＋終端タグを含む）を `state["history"]` と `state["master_summary"]` に書き込み、Discord Webhook で送信する |
| **終端タグ検出** | `domain/routing.py` : `_detect_directive` | `history[-1]` のテキスト中の `[FINISH]` / `[UNRESOLVED]` / `[ASK_*]` / `[AUDIT]` を文字列検索し、ディレクティブ名を返す |
| **グラフエッジ変換** | `domain/routing.py` : `routing_function` | `_detect_directive` の戻り値を LangGraph の遷移先エッジ名（`"summarize"` / `"unresolved"` / `"ask_claude"` 等）に変換する |
| **未解決終了処理** | `application/nodes.py` : `unresolved_handler`（async 関数） | `[UNRESOLVED]` ルート到達時に Discord へシステム通知を送信し、`analysis.collector.record_resolution("UNRESOLVED")` で評価ログに終了ステータスを記録する |
| **メトリクス用ルーティング推定** | `application/nodes.py` : `_infer_routing` | `_detect_directive` を呼び出し、評価ログ記録用にルーティング決定を推定する（グラフ制御とは独立） |
