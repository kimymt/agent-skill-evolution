---
name: agent-evolution
description: Evaluate and improve a shared SKILL.md using fixed tasks, selected coding agents, and recorded model settings. Use when asked to compare skill variants, run skill evolution, review evaluation evidence, or apply or roll back an evaluated skill version.
---

# スキルの比較・改善

共通CLIの導入と操作は、配布リポジトリの `README.md` を読む。同梱の `scripts/run.py` は、このリポジトリの `skills/agent-evolution/` から、リポジトリルートの `.venv/bin/agent-evolution` を起動する。従来どおり、CLIフォルダの隣に `agent-skills/agent-evolution/` がある配置でも動作する。

## 実行手順

通常の実行順は `start` → `baseline` → `evolve` → `evaluate` → `select` → `finalize` → `report` → `approve` → `promote`。設定ファイルのひな形、各サブコマンドの引数、人が承認する地点、`cancel` の使い方は [実行手順](references/procedure.md) を読む。

`start` の前に `doctor --config PATH` と `dataset validate --suite PATH` で前提を確認できる。手で書いた本文を評価する場合は `evolve` の代わりに `import-candidate` を使う。

## 作業終了時の起動確認

終了監視から呼ばれた場合は、[承認後の開始手順](references/completion-observer.md)を読む。終了時に失敗が残った作業だけ起動を提案し、人の明示的な承認を待つ。途中のエラーが解消した作業、未確認だけの作業、中断した作業は起動対象にしない。Claude Code、Codex、Grok CLI では会話内で確認する。製品ごとの登録先と信頼手順は参照文書に記載する。

起動の承認を得たら、対象スキル・失敗原因・再現課題を整理する。通知の承認だけで実モデル評価や正本への適用まで許可されたとは扱わない。対象、モデル、推論設定、未消費の評価・生成予算が既に明示されていれば引き継ぎ、不足する条件だけを確認する。

## 評価する

- 対象スキル、課題、使う製品・モデル・推論設定、実行上限を設定ファイルで固定する。1製品だけで開始できる。未選択の製品を勝手に追加しない。
- `doctor --config PATH` と `dataset validate` で前提を確認する。CLI版は省略・自動検出が可能で、明示した場合は完全一致を要求する。`start` はモデルなしで必要条件を検査し、スキル・課題・実環境を固定する。`baseline`、`evaluate`、`evolve`、`finalize` は実モデルを呼び得る。既存の利用許可と予算を引き継ぎ、未指定ならモデル呼び出し前に確定する。
- 現在版と候補版は同じモデル・推論設定で比較する。候補生成用のモデルは別設定にできる。高性能モデルへ自動切替しない。
- 最初は `demo` で一巡動作を確認できる。simulationの結果は性能改善の証拠にしない。
- `evolve` はGEPAで候補を探す。手で提案した本文を評価する場合は `import-candidate` を使う。探索中にholdoutを読まない。
- 候補登録時（`add_candidate`）には、ベースライン本文との差分による静的スキャンを `simulation` を含む全プロファイルで実行する。新規の `critical` / `high` 検出は候補を拒否（保存せず予算も消費しない）、`medium` / `low` は警告として `report.md`（`## Static scan warnings`）と `report_sha` に記録する。`--force` や除外設定は設けず、規則の調整は `src/agent_evolution/skill_scan.py` の直接編集のみで行う。正規表現検査には限界があるため、採用前の差分確認を省略しない。

## 結果と採用

- `report` の差分・課題別結果・未選択製品・費用不明の項目を確認する。評価した候補ハッシュと正本を区別する。
- 採用は `finalize` で適格と判定された候補のみ。承認は人が行う。人が候補ハッシュ・評価レポート・適用先を確認し、採用を指示した場合にだけ `approve` と `promote` を実行する。改善案の生成依頼だけでは正本を置き換えない。
- `rollback` は採用IDを指定する。競合時に正本を強制上書きしない。`approve`、`promote`、`rollback` はいずれも、対話端末では実行内容を表示してから y/N で確認し、対話端末でなければ `--yes` が必要。エージェントは `--yes` を自分で付けてはいけない。
- 隔離や秘密検出の失敗を回避するために、ホスト通常実行へ切り替えたり、採用条件を緩めたりしない。
- 終了監視は個別に設定したフック・拡張で行う。定期実行・全履歴の収集・他のプラグイン設定の変更はこのスキルの通常操作に含めない。Grok CLI 用の登録は `~/.grok/hooks/agent-evolution.json`。Grok は Claude のフック設定も読むため、Grok 上では `--agent grok` の入口だけを使い、Claude 向け登録を二重に動かさない。

参照: [GEPA](https://github.com/gepa-ai/gepa)、[Codexの権限](https://learn.chatgpt.com/docs/permissions)。
