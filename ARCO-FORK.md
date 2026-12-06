# ARCO fork ledger

This is the `plataplomo/hermes-antigravity-acp` fork of `rhgo1749/hermes-antigravity-acp`.
Branch `arco` is the install line: the latest upstream `main` plus the fork-only fixes listed below.
Each fix is one commit with one regression test. The test fails on pristine upstream and passes on `arco`.
Hermes installs the fork pinned by full SHA:

```
hermes plugins install 'git@github.com:plataplomo/hermes-antigravity-acp.git#hermes-plugin/antigravity-acp' \
  --ref <full-sha> --force --enable --yes-deps
```

No upstream PR is open for these commits unless one is listed.

## Current base

- Upstream base: `56945d5` (v0.10.0, `docs(readme): sync catalog v0.10.0 status and release gate link (#142)`).
- Branch: `fix/upgrade-56945d5` (= `arco`). The previous install line is tagged `arco-e3947ce` (base `9d9759a`).

## Carried fixes (upstream `56945d5` still lacks all of them)

The "lineage" column lists earlier SHAs of the same fix on older bases. They were rebased or cherry-picked, never merged upstream.

| # | Commit on `arco` | Lineage | Fix and reason | Regression test | Upstream status |
|---|---|---|---|---|---|
| 1 | `1f331db` fix(client): bound parked ACP processes across affinity keys | `4c5f66c`, `0c180cb`, `f04544f`, `01d09d2`, `d217d58`, `3ad5431`, `b6cbc20` | Replay warm pool: when a process is parked, expired entries are swept across all keys, and per-key and global caps apply. Before this, only revisited keys were cleaned, and parked `agy_acp_server` processes piled up under many affinity keys (gateway OOM). Env vars: `HERMES_ANTIGRAVITY_ACP_WARM_TTL_SECONDS` (30), `HERMES_ANTIGRAVITY_ACP_WARM_MAX_PER_KEY` (2), `HERMES_ANTIGRAVITY_ACP_WARM_MAX_TOTAL` (6). Upstream #135 later added the model to the pool key; the sweep and caps work with the 5-tuple key. | `tests/test_issue25_reaped_leader_boundary.py::test_warm_park_evicts_expired_entries_across_keys_and_caps_total` | absent upstream |
| 2 | `5afb17f` fix(client): mint conversation-unique tool-call ids before response_fingerprint | `5cd05f1`, `9cef7be`, `e572c18`, `28a9d7d` | Neon names its calls `call_1`/`call_2` on every turn. Hermes Core renames the duplicates after the provider returns, so the stored fingerprint never matched and every follow-up became a `frontier_mismatch` full replay, which looped (Replay engine). | `tests/test_fake_acp_e2e.py::test_reused_model_tool_call_id_keeps_continuation_delta` | absent upstream |
| 3 | `8864ec5` fix(parked): keep an offered effort-qualified model id over Hermes reasoning_effort | `0aa843d`, `02c6114`, `226ec6f`, `74c468f` | Parked-MCP replaced the `-xhigh` suffix with the effort from Hermes' global `agent.reasoning_effort` (`medium`), so `gemini-4-neon-xhigh` was served as `-medium`. | `tests/design_c/test_c_media_thinking.py::test_thinking_selection` (parametrized) | absent upstream |
| 4 | `8081de4` fix(parked): bound idle warm agy children across conversations | `82a4017`, `b3d2ba0`, `83e50d0`, `47d6923` | Process-wide LRU cap and TTL for idle Parked conversations that still hold a warm agy child. Env vars: `HERMES_ANTIGRAVITY_ACP_MCP_IDLE_TTL_SECONDS`, `HERMES_ANTIGRAVITY_ACP_MCP_MAX_IDLE_WARM`. | `tests/design_c/test_c_conversation.py::test_registry_caps_idle_warm_children_across_conversations` | absent upstream |
| 5 | `4b8c29f` fix(compat): isolate auxiliary call affinity from main ACP sessions | `552de4b`, `fc662ee` | Auxiliary calls (guardian, compression, title) ran under the main conversation's affinity because Hermes copies session ContextVars into worker threads. They reset or continued the main Parked session. The stable auxiliary `task` is now appended to the affinity. | `tests/design_c/test_c_conversation.py::test_auxiliary_guardian_call_does_not_reset_main_parked_or_continued_conversation`, `tests/test_hermes_compat.py::test_get_auxiliary_call_task_reads_loaded_contextvar_without_importing`, `tests/test_standalone_client.py::test_affinity_isolates_auxiliary_calls_by_task_in_replay_and_parked_seam` | absent upstream |
| 6 | `c714fd5` fix(parked): raise step deadline and initialize timeout with env overrides | `3d2a5aa` | The 90 s step deadline retired long xhigh thinking steps, and the 30 s initialize timed out on cold agy starts under load. New defaults: 300 s and 60 s. Env vars: `HERMES_ANTIGRAVITY_ACP_MCP_STEP_DEADLINE_SECONDS`, `HERMES_ANTIGRAVITY_ACP_MCP_INITIALIZE_TIMEOUT_SECONDS`. | `tests/design_c/test_c_conversation.py::test_step_deadline_default_and_env_override`, `::test_spawn_factory_initialize_timeout_default_and_env_override` | absent upstream |
| 7 | `0ff53de` fix(parked): ignore foreign provider acp_command leaked across fallback | `c6ec8d8` | After a fallback from another ACP provider, its `acp_command` (for example `claude`) leaked into the antigravity client config, and the wrong binary was launched. | `tests/design_c/test_c_plugin_opt_in.py::test_create_client_ignores_foreign_provider_acp_command_leaked_across_fallback` | absent upstream |
| 8 | `95b6efa` fix(parked): recycle warm agy child after bounded session opens | `ed1dbec` | agy 1.5.2 spawns a `localharness_external` child (~180 MiB) on every `session/new` and never reaps it on `session/close`. The warm child is recycled after `MAX_SESSIONS_PER_CONN=3` (env `HERMES_ANTIGRAVITY_ACP_MCP_MAX_SESSIONS_PER_CONN`). Merged with upstream #135's model-aware respawn. | `tests/design_c/test_c_conversation.py::test_warm_child_recycled_after_max_sessions_per_conn` | absent upstream |
| 9 | `a87c7e8` fix(parked): preserve compact progress ledger when replay trims active progress | `d755e64` | Trimming a replay to 180 KB dropped earlier progress steps, so the model repeated finished tool calls. Older steps are now compacted into one-line ledger entries before any step is dropped. | `tests/design_c/test_c_media_thinking.py::test_replay_budget_compacts_earlier_progress_ledger_before_dropping` | absent upstream |
| 10 | `f045cd7` fix(parked): resume_held across Hermes-expanded local tool_call batches | `e3947ce` | Hermes expands one model `tool_call` batch into local calls. The matcher rejected that shape and forced a full replay on every step. | `tests/design_c/test_matcher.py::test_resume_held_accepts_hermes_expanded_tool_call_batch`, `tests/design_c/test_c_conversation.py::test_resume_held_after_hermes_expanded_tool_call_batch_stays_on_same_prompt` | absent upstream |
| 11 | `4bb00c1` fix(parked): keep the progress ledger when system and active request fill the replay budget | new in this upgrade | When the system band plus `ACTIVE_REQUEST` alone filled the 180 KB budget, every progress message was dropped (`progress 0/N (0 compacted)`). Live case: a 215 KB cron prompt replayed after each tool step that outlived agy's 170 s `tools/call` deadline. The model restarted the task after each replay (11 times in one run) and hit the iteration cap. The fix reserves up to a quarter of the budget for the ledger and middle-trims the active request first, then the system band. | `tests/design_c/test_c_media_thinking.py::test_replay_budget_keeps_progress_ledger_when_system_and_active_fill_the_budget` (2 cases) | absent upstream |

## Dropped fixes (upstream superseded them)

| Commit(s) | Fix | Superseded by | Proof |
|---|---|---|---|
| `3125eee`, `e1e94ee` fix(client): re-select the requested model after session/resume | The official server does not persist `set_model` across `session/resume`, so a resumed session served the default flash model. | Upstream `69eef41` (#60, the same change merged upstream), `ce0cc2b` (#66), `944993b` (#67) | Neither commit is an ancestor of upstream `main`. Our test bodies `test_resumed_session_reselects_requested_model` and `test_resumed_session_already_on_requested_model_sends_no_selection` are byte-identical in upstream `main`, and both pass on pristine `56945d5`. |
| 2026-11-19 hand patch of the catalog install (never a commit) | Same resume model loss | Fork commit `3125eee`, then upstream #60 | n/a |

## Upgrade procedure

1. Run `git fetch origin && git fetch fork --no-tags`. Create a worktree branch from `origin/main`. Cherry-pick the carried commits in table order.
2. For each carried commit, run its regression test in a pristine worktree of the new base (with that commit's test files copied in). It must fail there and pass on the candidate. If it passes on pristine, upstream fixed it: move the row to "Dropped".
3. Run CI exactly as `.github/workflows/ci.yml` does (Python from `.python-version`, its pinned pytest/ruff, its `--ignore` list, `scripts/audit_public_tree.py`, the clean-env smoke). Use the same PATH for candidate and base. Compare FAILED/ERROR node IDs between them.
4. Push the branch, move `arco`, tag the old tip as `arco-<sha7>`, and reinstall pinned by full SHA.
