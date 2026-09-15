# AUTOMATION.md — AutoGPT

大ゴール: AIによる全自動開発の実現。人間より圧倒的に効率的に。(fleet共通)

## 発火 (Driver)

ローカルcrontab(実測 2026-09-15): 当repo宛の発火 0本。

## GitHub Actions

`.github/workflows` 実測35本 — すべて Significant-Gravitas/AutoGPT 上流のもの
(platform-autogpt-deploy-dev/prod・platform-*-ci・classic-*-ci・repo-* 系等)。
当cloneでは一切編集しない(上流起動のみ)。

## Entrypoint

crontab発火なし。workflowは上流repoのpush/PR/scheduleで起動。手動実行はrepo直下の
各script/test(classic=/autogpt・platform=/autogpt_platform)。

## Kill Switch

crontab該当行なし。workflowは上流管理のため当clone側からdisableしない。

## Coordination

fleet正本は `/home/jinno/business_notes/AUTOMATION.md`。当repoはその台帳配下。
上流mirror(Significant-Gravitas/AutoGPT・push不可)につき変更はlocal commitのみ。

## Status

2026-09-15 初版整備(実測: crontab突合0本・workflow列挙35本)。上流mirror対象外のため
pushせずlocal commit。※rebase(最新上流化)過程で旧版がskip消失したため再作成。

_最終更新: 2026-09-15_
