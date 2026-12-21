# ARCO fork ledger

This is the `plataplomo/hermes-antigravity-acp` fork of `rhgo1749/hermes-antigravity-acp`.
The versioned upgrade branch is the install line: the latest upstream `main` plus any fork-only fixes listed below.
Each fix is one commit with one regression test. The test fails on pristine upstream and passes on `arco`.
Hermes installs the fork pinned by full SHA:

```
hermes plugins install 'git@github.com:plataplomo/hermes-antigravity-acp.git#hermes-plugin/antigravity-acp' \
  --ref <full-sha> --force --enable --yes-deps
```

No upstream PR is open for these commits unless one is listed.

## Current base

- `fix/upgrade-486f69e`: upstream `486f69e` (v0.13.7), no code delta.

## Previous base

- Upstream base: `8ab6b2b` (v0.12.1, `docs: sync the catalog-pin references with the published 0.12.0 entry (#194)`).
- Branch: `fix/upgrade-8ab6b2b`. The previous install line is tagged `arco-54f6fc4` (base `56945d5`, v0.10.0).
- Code delta vs upstream `8ab6b2b`: **zero** (only this ledger file `ARCO-FORK.md` is added at repo root; `hermes-plugin/antigravity-acp/` is byte-identical to upstream `8ab6b2b`).

## Carried fixes

None — all 11 carried fixes from `arco-54f6fc4` landed upstream in v0.11.0–v0.12.1.

## Host runtime compatibility notes (v0.12.1)

- **Default isolated home (#187, `fc8b82a`):** `HERMES_ANTIGRAVITY_ACP_ISOLATED_HOME` now defaults to an isolated 0700 home under `<HERMES_HOME>/plugin-data/antigravity-acp/isolated-home` without copying vendor credentials. Hosts using existing `~/.gemini/antigravity-acp/acp_token.json` must explicitly opt out via `HERMES_ANTIGRAVITY_ACP_ISOLATED_HOME=0` (in `~/.hermes/.env` and systemd gateway drop-in) or run attended `login.py` into the isolated home.
- **Effort-model collapsing (#189, `765c865`):** `collapse_effort_models` defaults to `true`, while explicit offered effort-qualified model IDs (`-xhigh`, `-high`, `-medium`) are still honored per `#158` (`dcf8e88`). Hosts pinning explicit effort-qualified IDs in `config.yaml` / `model_overrides` may set `collapse_effort_models: false` via `hermes plugins config` to keep the uncollapsed sibling rows in `/model`.

## Dropped fixes (upstream superseded them)

| Commit(s) | Fix | Superseded by | Proof |
|---|---|---|---|
| `1f331db` (lineage `4c5f66c`..`b6cbc20`) fix(client): bound parked ACP processes across affinity keys | Replay warm pool cross-key expiry sweep, per-key cap (`2`), global cap (`6`) | Upstream `a951dcf` (#149/#155), refactored into `replay/warm_pool.py` in `e1279d6` (#168) | Upstream `tests/test_warm_process_pool.py` + adapted `test_warm_park_evicts_expired_entries_across_keys_and_caps_total` pass on pristine `8ab6b2b`. |
| `5afb17f` (lineage `5cd05f1`..`28a9d7d`) fix(client): mint conversation-unique tool-call ids before response_fingerprint | Replay continuation delta when model reuses `call_1`/`call_2` | Upstream `f19a97e` (#161) | `tests/test_fake_acp_e2e.py::test_reused_model_tool_call_id_keeps_continuation_delta` is in upstream and passes on pristine `8ab6b2b`. |
| `8864ec5` (lineage `0aa843d`..`74c468f`) fix(parked): keep an offered effort-qualified model id over Hermes reasoning_effort | Preserve `-xhigh`/`-high`/`-medium` over global `reasoning_effort` | Upstream `dcf8e88` (#158), plus `#192` (`e3d3f59`) | `tests/design_c/test_c_media_thinking.py::test_thinking_selection` + live probe of `select_model` on `8ab6b2b` confirm explicit effort IDs are preserved even with `collapse_effort_models=True`. |
| `8081de4` (lineage `82a4017`..`47d6923`) fix(parked): bound idle warm agy children across conversations | Process-wide LRU cap (`MAX_IDLE_WARM=4`) and TTL (`1800s`) for Parked warm children | Upstream `7a6e09f` (#156), schema in `9a17a9b` (#163) | `tests/design_c/test_c_conversation.py::test_registry_caps_idle_warm_children_across_conversations` is in upstream and passes on pristine `8ab6b2b`. |
| `4b8c29f` (lineage `552de4b`, `fc662ee`) fix(compat): isolate auxiliary call affinity from main ACP sessions | Append `auxiliary:<task>` to affinity for guardian/compression/title calls | Upstream `c103bdb` (#159) | `test_auxiliary_guardian_call_does_not_reset_main_parked_or_continued_conversation`, `test_get_auxiliary_call_task_reads_loaded_contextvar_without_importing`, `test_affinity_isolates_auxiliary_calls_by_task_in_replay_and_parked_seam` are in upstream and pass on pristine `8ab6b2b`. |
| `c714fd5` (lineage `3d2a5aa`) fix(parked): raise step deadline and initialize timeout with env overrides | Defaults `300s` step deadline and `60s` initialize timeout + env/config overrides | Upstream `7a6e09f` (#156), schema in `9a17a9b` (#163) | `test_step_deadline_default_and_env_override` and `test_spawn_factory_initialize_timeout_default_and_env_override` are in upstream and pass on pristine `8ab6b2b`. |
| `0ff53de` (lineage `c6ec8d8`) fix(parked): ignore foreign provider acp_command leaked across fallback | Ignore stale fallback `acp_command` from another provider | Upstream `c103bdb` (#159) | `tests/design_c/test_c_plugin_opt_in.py::test_create_client_ignores_foreign_provider_acp_command_leaked_across_fallback` is in upstream and passes on pristine `8ab6b2b`. |
| `95b6efa` (lineage `ed1dbec`) fix(parked): recycle warm agy child after bounded session opens | Recycle warm agy child after `MAX_SESSIONS_PER_CONN=3` | Upstream `7a6e09f` (#156), schema in `9a17a9b` (#163) | `tests/design_c/test_c_conversation.py::test_warm_child_recycled_after_max_sessions_per_conn` is in upstream and passes on pristine `8ab6b2b`. |
| `a87c7e8` (lineage `d755e64`) fix(parked): preserve compact progress ledger when replay trims active progress | Compact older progress steps into ledger before dropping | Upstream `a0fb158` (#162) | `tests/design_c/test_c_media_thinking.py::test_replay_budget_compacts_earlier_progress_ledger_before_dropping` is in upstream and passes on pristine `8ab6b2b`. |
| `f045cd7` (lineage `e3947ce`) fix(parked): resume_held across Hermes-expanded local tool_call batches | Accept Hermes-expanded local `tool_call` batches without full replay | Upstream `c103bdb` (#159) | `test_resume_held_accepts_hermes_expanded_tool_call_batch` and `test_resume_held_after_hermes_expanded_tool_call_batch_stays_on_same_prompt` are in upstream and pass on pristine `8ab6b2b`. |
| `4bb00c1` fix(parked): keep the progress ledger when system and active request fill the replay budget | Reserve budget for progress ledger and middle-trim active request / system band | Upstream `a0fb158` (#162) | `tests/design_c/test_c_media_thinking.py::test_replay_budget_keeps_progress_ledger_when_system_and_active_fill_the_budget` is in upstream and passes on pristine `8ab6b2b`. |
| `3125eee`, `e1e94ee` fix(client): re-select the requested model after session/resume | Re-select requested model after `session/resume` | Upstream `69eef41` (#60), `ce0cc2b` (#66), `944993b` (#67) | Both upstream tests pass on pristine `56945d5` and `8ab6b2b`. |
| 2026-11-19 hand patch of the catalog install (never a commit) | Same resume model loss | Fork commit `3125eee`, then upstream #60 | n/a |

## Upgrade procedure

1. Run `git fetch origin && git fetch fork --no-tags`. Create a worktree branch from `origin/main`. Cherry-pick any carried commits in table order.
2. For each carried commit, run its regression test in a pristine worktree of the new base (with that commit's test files copied in). It must fail there and pass on the candidate. If it passes on pristine, upstream fixed it: move the row to "Dropped".
3. Run CI exactly as `.github/workflows/ci.yml` does (Python from `.python-version`, its pinned pytest/ruff, its `--ignore` list, `scripts/audit_public_tree.py`, the clean-env smoke). Use the same PATH for candidate and base. Compare FAILED/ERROR node IDs between them.
4. Push the branch, move `arco`, tag the old tip as `arco-<sha7>`, and reinstall pinned by full SHA.
