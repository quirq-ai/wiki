<!-- quirq-wiki-generated repo=xo-space dir=tests -->

# xo-space / tests

Source: [tests](https://github.com/quirq-ai/xo-space/tree/main/tests) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

XO Cowork API tests. Functions: `_runner_without_debug`. Contains tests.

[`tests/__init__.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/__init__.py) · code · 1534 bytes

### chat_today_probe.py

Today's `/api/chat` for agents without a storm runtime, as a client sees it through
`server.app` (H4, ch 17 §5; sedc 09 #6): the prompt's answer, the stream's bytes, a
reconnect's, abort, and what each agent's chat code was handed. Runnable as a script via `if
__name__ == '__main__'`. Functions: `observe`, `main`. Contains tests.

[`tests/chat_today_probe.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/chat_today_probe.py) · code · 8893 bytes

### doctor_sandbox.py

A healthy Space built from the two golden samples, for xo-doctor tests. Classes:
`DoctorSandbox`. Functions: `snapshot`. Contains tests.

[`tests/doctor_sandbox.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/doctor_sandbox.py) · code · 4183 bytes

### frozen_probe.py

What the frozen-surface test reads in one agent's sealed interpreter (storm ch 17 §4; sedc
04 §5): every frozen route answered through `server.app` (without its lifespan), the daily
usage report as it would be sent, the provider-key and secrets writes over fake values, and
observation over one session row in today's `/api/chat` shape. Runnable as a script via `if
__name__ == '__main__'`. Functions: `main`. Contains tests.

[`tests/frozen_probe.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/frozen_probe.py) · code · 12402 bytes

### frozen_sandbox.py

A sealed machine for the frozen-surface tests (storm ch 05 §6, ch 06 §2). Classes:
`Sandbox`. Functions: `agents`, `scrub_env`.

[`tests/frozen_sandbox.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/frozen_sandbox.py) · code · 5020 bytes

### install_sh_harness.sh

tests/install_sh_harness.sh — exercises install.sh's resolve_repo_dir, fetch_repo and
print_restart_hint in isolation. Shebang `#!/usr/bin/env bash`. Functions: `ok`, `bad`,
`check`, `detect`, `run`, `err`, `expect_stop`, `commit_installer`, `add_acl`, `fetch`, and
3 more.

[`tests/install_sh_harness.sh`](https://github.com/quirq-ai/xo-space/blob/main/tests/install_sh_harness.sh) · code · 20553 bytes

### launchpad_kit.py

A fake GitHub and a fake xo-launchpad for the Launchpad deploy tests. Classes: `World`.
Functions: `git`, `make_project`, `events`, `temp_root`, `remove`.

[`tests/launchpad_kit.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/launchpad_kit.py) · code · 25385 bytes

### repo_files.py

The files a checkout can ship: git's own list (tracked, plus new and not ignored).
Functions: `repo_files`.

[`tests/repo_files.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/repo_files.py) · code · 929 bytes

### required_tools.py

The external tools the repo-wide checks shell out to (bash, git, node). Functions:
`clean_env`, `require_tools`. Contains tests.

[`tests/required_tools.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/required_tools.py) · code · 3049 bytes

### storm_comms_kit.py

Storm's conversation layer on the fake claude CLI: the engine, the review queue with the
conversation's hooks, the chats and the jobs (the scheduler's agent runner, in the kit's
state root), and storm's routes served by a real server on a free loopback port, so a fake
CLI calls `xo_comms` over HTTP exactly as the real one does (`tests/fakes mcp` step).
Classes: `Commits`, `CommsTestCase`. Functions: `app`. Built with FastAPI. Contains tests.

[`tests/storm_comms_kit.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/storm_comms_kit.py) · code · 8629 bytes

### storm_engine_kit.py

A storm engine on the fake claude CLI, in a temp state root, home and projects root, with a
manual clock (no real sleeps for timers), a memory reader the test controls and a space
advisory of its own on that clock, whose model-free read (`request_read`) answers at once:
the account the runtime is logged in as, nothing used, no paid usage. Classes:
`ManualClock`, `Recorder`, `Desk`, `Kit`. Functions: `message`. Contains tests.

[`tests/storm_engine_kit.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/storm_engine_kit.py) · code · 17541 bytes

### storm_review_kit.py

The review queue on an engine on the fake claude CLI, with its routes served in the engine's
own event loop (`tests/storm_engine_kit.py`). Classes: `ReviewTestCase`. Functions: `app`.
Built with FastAPI. Contains tests.

[`tests/storm_review_kit.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/storm_review_kit.py) · code · 3591 bytes

### storm_stream_kit.py

A client of storm's stream, for tests: it folds frames into blocks by the rules every UI
follows (ch 09 §3, §5), so a test can compare what a person would see live, after a
reconnect, and in history. Classes: `Client`. Functions: `parse_sse`, `place`, `follow`,
`replayed`.

[`tests/storm_stream_kit.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/storm_stream_kit.py) · code · 7431 bytes

### storm_worktrees_kit.py

Real git repositories in a temp folder for storm's worktree tests (git is not an agent CLI).
Functions: `git_env`, `sh`, `repo`, `head`, `branches`, `worktree_paths`. Contains tests.

[`tests/storm_worktrees_kit.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/storm_worktrees_kit.py) · code · 1915 bytes

### test_account_listeners.py

A sign-in's account listeners: Codex's `openai` credential read from its own file, what
OpenClaw and Hermes set up from it, the dispatch in `events.changed`, and Grok Build's local
login check. Runnable as a script via `if __name__ == '__main__'`. Classes: `TempHome`,
`CodexCredentialTest`, `OpenClawTest`, `HermesTest`, `DispatchTest`, `ClaudeConfigDirTest`,
`CliLoginTest`. Functions: `_jwt`. Contains tests.

[`tests/test_account_listeners.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_account_listeners.py) · code · 14464 bytes

### test_acp_activity.py

Python module `test_acp_activity.py`. Classes: `Rows`, `Lines`.

[`tests/test_acp_activity.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_acp_activity.py) · code · 5766 bytes

### test_acp_runtimes.py

Python module `test_acp_runtimes.py`. Classes: `PermissionModeTests`, `RunningTests`,
`ObservationTests`, `AcpEngineTests`. Contains tests.

[`tests/test_acp_runtimes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_acp_runtimes.py) · code · 6282 bytes

### test_acp_session.py

The shared ACP session with each CLI's additions, against the wire shapes grok sent on 11-27
(a sealed probe session on its own login): permission requests filled from their tool call,
titles made from a machine name, Stop answering what is open, questions, steering and usage.
Runnable as a script via `if __name__ == '__main__'`.

[`tests/test_acp_session.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_acp_session.py) · code · 30271 bytes

### test_activity_state.py

Python module `test_activity_state.py`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `ActivityStateTests`. Contains tests.

[`tests/test_activity_state.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_activity_state.py) · code · 4851 bytes

### test_adapter_chat_default.py

An adapter whose agent chats on a storm runtime has no chat of its own (storm PR 19; sedc 09
#5): it still constructs (`/providers/status` and the runtime build `ClaudeCodeAdapter({})),
its run and stream` refuse, and `chats()` says so from the class alone. Runnable as a script
via `if __name__ == '__main__'`. Classes: `NoChat`, `Chats`, `DefaultChatTests`. Contains
tests.

[`tests/test_adapter_chat_default.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_adapter_chat_default.py) · code · 1704 bytes

### test_advisory.py

The space advisory: facts only, each with its source and age, and stale shown as unknown.
Runnable as a script via `if __name__ == '__main__'`. Classes: `Clock`, `UsageRuleTests`,
`SnapshotTests`, `MachineTests`, `SessionTests`, `Reader`, `ReadTests`. Functions: `event`,
`advisory`, `fake_proc`, `read`, `settle`. Contains tests.

[`tests/test_advisory.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_advisory.py) · code · 29808 bytes

### test_agent_env.py

Python module `test_agent_env.py`. Runnable as a script via `if __name__ == '__main__'`.
Classes: `AgentEnvTests`. Contains tests.

[`tests/test_agent_env.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_agent_env.py) · code · 2339 bytes

### test_agent_seams.py

The two seams: only `space_agent() and default_runtime()` read AGENT_NAME, DEFAULT_AGENT and
the Space's preferred runtime, every call, and an exception Space keeps its own agent
whatever runtime threads prefer. Runnable as a script via `if __name__ == '__main__'`.
Classes: `SeamGuardTests`, `SeamOrderTests`. Functions: `_sources`, `_reads_env`. Contains
tests.

[`tests/test_agent_seams.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_agent_seams.py) · code · 5956 bytes

### test_agy_acp.py

The agy runtime on `agy acp` (the Agent Client Protocol, agy 1.5.15+) against its fake: the
transport choice, a turn's stream, XO's hook in agy's Auto, agy's own asks, interrupt, live
updates, resume, sub-agents and plans. Runnable as a script via `if __name__ == '__main__'`.
Classes: `TransportTests`, `WireTests`, `AcpCase`, `TurnTests`, `AutoTests`, `ControlTests`,
`SubagentTests`, `PlanTests`. Functions: `settings`, `of`. Contains tests.

[`tests/test_agy_acp.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_agy_acp.py) · code · 34327 bytes

### test_agy_plugin.py

XO's agy plugin (storm ch 04 §2–§3): its installer, and its hook and MCP relay outside an XO
session (they must do nothing there) and when XO doesn't answer (the hook refuses). Runnable
as a script via `if __name__ == '__main__'`. Classes: `InstallTests`, `HookTests`. Contains
tests.

[`tests/test_agy_plugin.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_agy_plugin.py) · code · 4573 bytes

### test_agy_protocol.py

The part of agy the agy runtime codes against, checked against the installed CLI, model-free
(storm ch 04 §11; ch 06: the last known good revision). Runnable as a script via `if
__name__ == '__main__'`. Classes: `AgyProtocolTests`. Functions: `_binary`, `_env`. Contains
tests.

[`tests/test_agy_protocol.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_agy_protocol.py) · code · 3314 bytes

### test_agy_runtime.py

The agy runtime (storm ch 04) against its fake CLI: XO's hook answers per mode, the role
prompt and hidden context, idle, interrupts, updates, plans, sub-agents, the comms relay;
and what it supports. Runnable as a script via `if __name__ == '__main__'`. Classes:
`SupportTests`, `FindBinaryTests`, `EffortOrderTests`, `ModelsTests`, `SessionCase`,
`RunningTests`, `ModeTests`, `UsageReportTests`, and 9 more.

[`tests/test_agy_runtime.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_agy_runtime.py) · code · 55459 bytes

### test_agy_usage.py

agy usage: its own per-call usage records (fresh input, cache reads and writes, output),
each call on its own step's day, failed calls counted as unreported (never as zero), and
sub-agents' calls under their root conversation. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `AgyStore`, `AgyUsageTests`. Functions: `pb`, `at`, `step_row`,
`call_row`, `build_fixture`. Contains tests.

[`tests/test_agy_usage.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_agy_usage.py) · code · 12904 bytes

### test_agy_wire.py

The agy runtime's wire and its pure parts (storm ch 04 §7–§10): agy 1.4.10's stream-json as
events, its tools in neutral terms, its command line, its account and usage report, and its
transcripts. Runnable as a script via `if __name__ == '__main__'`. Classes: `WireTests`,
`ToolTests`, `ArgvTests`, `AccountTests`, `UsageReadTests`, `TranscriptTests`. Functions:
`argv_for`, `write_transcripts`, `names`. Contains tests.

[`tests/test_agy_wire.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_agy_wire.py) · code · 28664 bytes

### test_automation_review_fixes.py

The automation review's fixes (2026-11-27), one test each; each fails without its fix.
Classes: `TryReadOnlyTests`, `JobFireTests`, `TryCardTests`, `ImportableGuardTests`.
Contains tests.

[`tests/test_automation_review_fixes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_automation_review_fixes.py) · code · 7686 bytes

### test_background.py

services/background.py: records, never raises, never leaks secrets. Runnable as a script via
`if __name__ == '__main__'`. Classes: `_Loop`, `RecordTests`, `SnapshotCopyTest`,
`RedactTests`. Contains tests.

[`tests/test_background.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_background.py) · code · 5189 bytes

### test_background_wiring.py

The watcher records its ticks and step failures; server.py registers every long-running
task. Runnable as a script via `if __name__ == '__main__'`. Classes: `WatcherRecordsTests`,
`ServerRegistersTasksTests`. Contains tests.

[`tests/test_background_wiring.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_background_wiring.py) · code · 5538 bytes

### test_boot_setup.py

Boot setup: the named agent and each installed runtime run `setup.sh`; only the named one
may write .env. Runnable as a script via `if __name__ == '__main__'`. Classes:
`BootSetupTests`. Contains tests.

[`tests/test_boot_setup.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_boot_setup.py) · code · 2119 bytes

### test_branding.py

Workspace branding persists validated changes without touching real state. Runnable as a
script via `if __name__ == '__main__'`. Classes: `BrandingTests`. Functions: `image_bytes`.
Built with FastAPI. Contains tests.

[`tests/test_branding.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_branding.py) · code · 13234 bytes

### test_browser_guard.py

server.py wiring that routers/browser_guard.py depends on. Runnable as a script via `if
__name__ == '__main__'`. HTTP routes: `GET /api/anything`. Classes:
`ServerForwardingWiringTests`, `BrowserWriteGuardTests`, `ListenAddressDefaultTests`. Built
with FastAPI. Contains tests.

[`tests/test_browser_guard.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_browser_guard.py) · code · 9877 bytes

### test_catalog_rows.py

The one row builder: /api/models' rows field by field, a runtime's models route (aliases
inside a model's row) and comms' list_models. Classes: `RowsTests`. Functions:
`test_saved_models_round_trip_every_field`. Built with FastAPI. Contains tests.

[`tests/test_catalog_rows.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_catalog_rows.py) · code · 6081 bytes

### test_chat_without_runtime.py

H4 (ch 17 §5; sedc 09 #6): an agent without a storm runtime chats exactly as it did before
the chat API switch. Runnable as a script via `if __name__ == '__main__'`. Classes:
`ChatWithoutRuntimeTests`. Contains tests.

[`tests/test_chat_without_runtime.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_chat_without_runtime.py) · code · 2214 bytes

### test_checkout_hygiene.py

What the checkout itself may carry, so data files cannot steer the suite. Runnable as a
script via `if __name__ == '__main__'`. Classes: `CheckoutHygiene`. Functions:
`is_env_file`. Contains tests.

[`tests/test_checkout_hygiene.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_checkout_hygiene.py) · code · 3110 bytes

### test_claude_project_encoding.py

Claude Code's transcript-folder encoding, and observation finding sessions whose working
directory holds `. Runnable as a script via `if __name__ == '__main__'`. Classes:
`EncodePathTests`, `_Tree`, `NativeFileTests`, `DiscoveryTests`, `ProjectIdTests`. Contains
tests.

[`tests/test_claude_project_encoding.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_claude_project_encoding.py) · code · 4810 bytes

### test_claude_runtime.py

"""The claude_code runtime against its fake CLI (storm ch 02; ch 18 §2 PR 6). Contains
tests.

[`tests/test_claude_runtime.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_claude_runtime.py) · code · 117531 bytes

### test_claude_usage.py

Claude's usage, as the space advisory needs it (storm plan W4, "Claude's usage in Settings ›
Runtimes"): every window claude reports, its paid-usage facts, a report with no number
keeping the last, the read through claude's own `get_usage` (no model call, no token in XO's
hands), and each turn's own cost and context size. Runnable as a script via `if __name__ ==
'__main__'`.

[`tests/test_claude_usage.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_claude_usage.py) · code · 17478 bytes

### test_claude_usage_ledger.py

A turn's tokens count every API call: root's, sub-agents' kept apart, and a cut turn's
calls. Runnable as a script via `if __name__ == '__main__'`. Classes: `LedgerTest`.
Functions: `start`, `delta`, `assistant`, `result`, `feed`, `usage_of`. Contains tests.

[`tests/test_claude_usage_ledger.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_claude_usage_ledger.py) · code · 5455 bytes

### test_codex_native_optimizations.py

Model-free smoke tests against the installed app-server, with isolated config. Classes:
`NativeTests`. Contains tests.

[`tests/test_codex_native_optimizations.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_codex_native_optimizations.py) · code · 4462 bytes

### test_codex_optimizations.py

Regression cases for startup, readiness, and session-lifetime buffering. Classes:
`RetentionTests`, `StartupTests`. Functions: `feed`. Contains tests.

[`tests/test_codex_optimizations.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_codex_optimizations.py) · code · 11462 bytes

### test_codex_plugin_package.py

The marketplace must install a complete, relocatable Codex plugin bundle. Runnable as a
script via `if __name__ == '__main__'`. Classes: `CodexPluginPackageTests`. Contains tests.

[`tests/test_codex_plugin_package.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_codex_plugin_package.py) · code · 4095 bytes

### test_codex_plugin_runtime.py

Exercise the shipped plugin launcher without network, login or a live server. Runnable as a
script via `if __name__ == '__main__'`. Classes: `CodexPluginRuntimeTests`. Contains tests.

[`tests/test_codex_plugin_runtime.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_codex_plugin_runtime.py) · code · 13336 bytes

### test_codex_protocol.py

The part of codex's app-server protocol the codex runtime codes against, checked against the
installed CLI's own schema (storm ch 03 §1, §11). Runnable as a script via `if __name__ ==
'__main__'`. Classes: `ProtocolTests`. Functions: `_methods`, `_enum_values`. Contains
tests.

[`tests/test_codex_protocol.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_codex_protocol.py) · code · 7848 bytes

### test_codex_remote_control.py

Codex Remote Control service, against fake codex-cli 0.152.x output. Runnable as a script
via `if __name__ == '__main__'`. Classes: `FakeCli`, `_IsolatedState`,
`ParseJsonObjectTests`, `CollapseCliErrorTests`, `SmallHelperTests`, `ResolveBinaryTests`,
`FailureClassificationTests`, `LivePidTests`, and 11 more. Functions: `_result`, `_json`.
Contains tests.

[`tests/test_codex_remote_control.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_codex_remote_control.py) · code · 38008 bytes

### test_codex_rollout_messages.py

Codex rollout → MessageResponse conversion. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `CodexUserTurnTests`, `CodexReasoningTests`, `CodexSessionTitleTests`.
Functions: `line`, `labelled_user_item`, `user_item`, `context_item`,
`unlabelled_user_item`, `developer_item`, `user_event`, `assistant_item`, and 4 more.
Contains tests.

[`tests/test_codex_rollout_messages.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_codex_rollout_messages.py) · code · 12581 bytes

### test_codex_runtime.py

"""The codex runtime against its fake app-server (storm ch 03; C1). Contains tests.

[`tests/test_codex_runtime.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_codex_runtime.py) · code · 93716 bytes

### test_command_executor.py

Python module `test_command_executor.py`. Classes: `CommandSpecTests`, `SafeArgTests`,
`RunSpecTests`, `SkillCatalogArgvTests`, `OneExecutorTests`. Functions: `run`. Contains
tests.

[`tests/test_command_executor.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_command_executor.py) · code · 34656 bytes

### test_command_log_dedupe.py

The command log writes an unchanged output once, and expanding it gives the full log byte
for byte. Runnable as a script via `if __name__ == '__main__'`. Classes: `DedupeTests`.
Functions: `result`. Contains tests.

[`tests/test_command_log_dedupe.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_command_log_dedupe.py) · code · 10584 bytes

### test_command_stream.py

The executor's process ownership: run kills on cancel, spawn_stream starts long-lived
processes that are listed until they exit, and reap_orphan stops only the exact process a
registry row names, and only when the caller proves every process it would stop is its own.
Runnable as a script via `if __name__ == '__main__'`. Classes: `_Async`, `RunCancelTests`,
`SpawnStreamTests`, `ReapOrphanTests`. Functions: `alive`, `ours`. Contains tests.

[`tests/test_command_stream.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_command_stream.py) · code · 17484 bytes

### test_command_sync_lifecycle.py

Synchronous command timeouts clean up helpers, not just their parent. Classes:
`SyncCommandLifecycleTests`, `_Interrupted`, `SyncCommandInterruptTests`. Contains tests.

[`tests/test_command_sync_lifecycle.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_command_sync_lifecycle.py) · code · 4415 bytes

### test_composio.py

Tests for the Composio connector subpackage. Classes: `_ComposioBase`,
`ToolkitRegistryTests`, `MigrationTests`, `ServiceDegradationTests`, `MultiAccountTests`,
`ActionPrefsTests`, `RemovedEndpointTests`, `McpProxyTests`, and 3 more. Functions:
`_enable`, `_make_request`, `_row`. Contains tests.

[`tests/test_composio.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_composio.py) · code · 82925 bytes

### test_composio_byo.py

Bring-your-own-key Composio: local key store and SDK client. Runnable as a script via `if
__name__ == '__main__'`. Classes: `_KeyBase`, `SourceTests`, `FileTests`, `ClientTests`,
`ServiceBackendTests`, `IdentityGateTests`, `StaleGatingErrorTests`,
`ConnectionsSignedInTests`, and 2 more. Functions: `_sdk_stub`, `_req`. Contains tests.

[`tests/test_composio_byo.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_composio_byo.py) · code · 19061 bytes

### test_composio_mcp.py

Tests for the manifest-driven Composio MCP install (`composio/mcp.py`). Runnable as a script
via `if __name__ == '__main__'`. Classes: `_TempConfig`, `ManifestBlockTests`,
`ManifestBlockRejectionTests`, `TomlWriterTests`, `JsonWriterTests`,
`NestedJsonAndPruneTests`, `YamlWriterTests`, `GatewayWiringTests`. Functions: `_target`,
`_target_with_legacy`. Contains tests.

[`tests/test_composio_mcp.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_composio_mcp.py) · code · 29240 bytes

### test_connect_golden.py

Golden recordings of every old Connect URL, against stub CLIs. Runnable as a script via `if
__name__ == '__main__'`. Classes: `Stubs`, `GoldenConnectTests`. Functions: `routers`,
`endpoint`, `frames`, `replay`, `record`. Contains tests.

[`tests/test_connect_golden.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_connect_golden.py) · code · 9436 bytes

### test_connections_bff.py

Routes for polled connections: thin over the connections service. Runnable as a script via
`if __name__ == '__main__'`. Classes: `ConnectionsRoutesTests`,
`ServiceEntryAccountFieldsTests`. Functions: `client`. Built with FastAPI. Contains tests.

[`tests/test_connections_bff.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_connections_bff.py) · code · 13968 bytes

### test_connections_collectors.py

The collectors catalog and the payload mapping into events.jsonl lines. Runnable as a script
via `if __name__ == '__main__'`. Classes: `CatalogTests`, `IdentityTests`,
`RenderArgsTests`, `LookupAndTimeTests`, `ExtractGmailTests`, `ExtractCalendarTests`,
`ExtractWarningsTests`, `ExtractNotionTests`, and 1 more. Functions: `gmail_spec`,
`message`. Contains tests.

[`tests/test_connections_collectors.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_connections_collectors.py) · code · 31220 bytes

### test_connections_mcp_client.py

The streamable-HTTP JSON-RPC client behind the connections poller. Runnable as a script via
`if __name__ == '__main__'`. Classes: `Upstream`, `_Base`, `CallToolTests`,
`ToolResultJsonTests`, `ErrorTextTests`, `RouterUpstream`, `ExecuteToolTests`,
`EchoUpstream`, and 2 more. Functions: `run`, `router_call`, `methods`. Contains tests.

[`tests/test_connections_mcp_client.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_connections_mcp_client.py) · code · 34956 bytes

### test_connections_poller.py

"""The connections poller: due checks, the per-toolkit lock, dedupe, error isolation, the
identity and scope failure paths, and the tick summary. Runnable as a script via `if
__name__ == '__main__'`. Contains tests.

[`tests/test_connections_poller.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_connections_poller.py) · code · 72760 bytes

### test_connections_store.py

The per-connection files under `~/.quirq/connections//`. Runnable as a script via `if
__name__ == '__main__'`. Classes: `_Base`, `PathsAndValidationTests`, `ConfigTests`,
`StateTests`, `EventsTests`, `AccountsTests`, `RemoveTests`. Functions: `ev`. Contains
tests.

[`tests/test_connections_store.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_connections_store.py) · code · 29570 bytes

### test_contract_modes.py

Python module `test_contract_modes.py`. Functions: `test_modes`,
`test_update_takes_no_mode`. Contains tests.

[`tests/test_contract_modes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_contract_modes.py) · code · 448 bytes

### test_coworker_updates.py

Settings > Updates (`services/coworker/updates`): checking the installed xo-space and xo-
coworker against a branch, starting the runner, and reading its progress. Runnable as a
script via `if __name__ == '__main__'`. Classes: `UpdateRouteTests`, `RunnerScriptTests`,
`ReinstallTests`, `LsRemoteHeadsTests`, `FilesDifferTests`. Built with FastAPI. Contains
tests.

[`tests/test_coworker_updates.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_coworker_updates.py) · code · 28427 bytes

### test_coworker_versions.py

GET /api/coworker/xo-projects/{id}/version: a file's exact bytes at a commit
(services/coworker/versions), for the coworker UI's Changes view. Runnable as a script via
`if __name__ == '__main__'`. Classes: `VersionRouteTests`. Functions: `sh`. Built with
FastAPI. Contains tests.

[`tests/test_coworker_versions.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_coworker_versions.py) · code · 6367 bytes

### test_data_file_rules.py

Rules 2 to 4 for the data files XO Space writes. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `_Sandbox`, `EventLineTests`, `SchemaStampTests`, `TimeFormatTests`.
Contains tests.

[`tests/test_data_file_rules.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_data_file_rules.py) · code · 4960 bytes

### test_doctor_catalog.py

The catalog: every parsed file is described, and no two read alike. Runnable as a script via
`if __name__ == '__main__'`. Classes: `CatalogCoverageTests`, `LevelPolicyTests`,
`LabelTests`, `EvidenceTests`. Contains tests.

[`tests/test_doctor_catalog.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_catalog.py) · code · 6028 bytes

### test_doctor_checks.py

One breakage on top of the healthy samples gives the expected finding. Runnable as a script
via `if __name__ == '__main__'`. Classes: `SpaceIdentityTests`, `DuplicateIdTests`,
`StaleTempTests`, `LayoutTests`, `LegacyTests`, `HeartbeatTests`,
`NoActiveAgentResolutionTests`, `GrowthTests`, and 2 more. Contains tests.

[`tests/test_doctor_checks.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_checks.py) · code · 15003 bytes

### test_doctor_content.py

Content the owning store can't use is reported, in the store's own words. Runnable as a
script via `if __name__ == '__main__'`. Classes: `ValidatorSeamTests`, `ContentSandbox`,
`ContentTests`, `StoreAgreementTests`. Contains tests.

[`tests/test_doctor_content.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_content.py) · code · 6464 bytes

### test_doctor_every_finding.py

No finding is built without a headline and a next step (#188 design §1). Runnable as a
script via `if __name__ == '__main__'`. Classes: `EveryFindingTests`. Contains tests.

[`tests/test_doctor_every_finding.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_every_finding.py) · code · 1265 bytes

### test_doctor_history.py

History: the Space timeline and project timelines (#188 issue 6). Classes: `HistoryTests`.
Contains tests.

[`tests/test_doctor_history.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_history.py) · code · 2490 bytes

### test_doctor_inventory.py

The doctor's inventory is held to what this xo-space ships. Runnable as a script via `if
__name__ == '__main__'`. Classes: `InventoryCoversTheFixtures`, `StampRequiredTests`,
`WalkFilesTests`. Functions: `_fixture_files`. Contains tests.

[`tests/test_doctor_inventory.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_inventory.py) · code · 9053 bytes

### test_doctor_leftovers.py

Architecture §9.1: what counts as leftover, and when no action is offered. Runnable as a
script via `if __name__ == '__main__'`. Classes: `LeftoverSandbox`, `RuntimeKeyDriftTests`,
`DetectionTests`, `RuntimeSplitTests`, `LastKnownNameTests`, `MoveAsideTests`,
`NameSourceTests`, `IdentityLostTests`. Contains tests.

[`tests/test_doctor_leftovers.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_leftovers.py) · code · 29576 bytes

### test_doctor_liveness.py

Liveness: the task record and what each component leaves on disk. Classes:
`LivenessSandbox`, `WatcherTests`, `WatcherDisabledTests`, `ComponentTests`,
`ConnectionsTests`, `GitHubTests`, `SchedulerTests`, `UsageTests`, and 1 more. Functions:
`_stamp`. Contains tests.

[`tests/test_doctor_liveness.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_liveness.py) · code · 32066 bytes

### test_doctor_model.py

The report's finding shape: v1 fields unchanged, #188 fields added. Runnable as a script via
`if __name__ == '__main__'`. Classes: `FindingShapeTests`, `FindingCountsTests`. Contains
tests.

[`tests/test_doctor_model.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_model.py) · code · 2738 bytes

### test_doctor_read_findings.py

Read findings say which file, what breaks, what happens by itself, and what to do. Classes:
`ReadFindingTests`. Contains tests.

[`tests/test_doctor_read_findings.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_read_findings.py) · code · 9669 bytes

### test_doctor_reading.py

xo-doctor reads a file into exactly one outcome and never returns its content. Runnable as a
script via `if __name__ == '__main__'`. Classes: `ClassifyTests`, `MeasureTreeTests`,
`PrintableTests`, `ModelTests`, `EvidenceAndTailTests`. Contains tests.

[`tests/test_doctor_reading.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_reading.py) · code · 12867 bytes

### test_doctor_regressions.py

Each item of the issue is pinned by its own test in the doctor test modules. Classes:
`TheUsersBrokenSpaceTests`. Contains tests.

[`tests/test_doctor_regressions.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_regressions.py) · code · 2387 bytes

### test_doctor_relate.py

relate: one entry per underlying problem (#188 design §10). Classes: `LeftoverFoldTests`,
`ProjectIdentityFoldTests`, `ProjectsRootFoldTests`, `ComponentFoldTests`. Contains tests.

[`tests/test_doctor_relate.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_relate.py) · code · 5659 bytes

### test_doctor_routes.py

HTTP translation only: worker thread, guard, error mapping. Runnable as a script via `if
__name__ == '__main__'`. Classes: `DoctorRouteTests`, `OneRunAtATimeTests`. Built with
FastAPI. Contains tests.

[`tests/test_doctor_routes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_routes.py) · code · 6089 bytes

### test_doctor_run.py

A doctor run: healthy baseline, error isolation, and the read-only contract. Runnable as a
script via `if __name__ == '__main__'`. Classes: `BaselineTests`, `ReadCheckTests`,
`CoverageTests`, `ReportSizeTests`, `ReadOnlyTests`, `HostileFileTests`. Built with FastAPI.
Contains tests.

[`tests/test_doctor_run.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_run.py) · code · 17999 bytes

### test_doctor_seams.py

The private names the doctor borrows from other modules still exist. Runnable as a script
via `if __name__ == '__main__'`. Classes: `PrivateSeamsTests`. Contains tests.

[`tests/test_doctor_seams.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_seams.py) · code · 1384 bytes

### test_doctor_special.py

Links, FIFOs and devices at state paths are reported, never opened. Classes:
`SpecialEntryTests`. Contains tests.

[`tests/test_doctor_special.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_doctor_special.py) · code · 3977 bytes

### test_env_blank_shadow.py

Blank exports must not shadow real `.env` values. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `PruneBlankEnvShadowsTests`. Contains tests.

[`tests/test_env_blank_shadow.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_env_blank_shadow.py) · code · 3857 bytes

### test_env_whitelist.py

The agent-neutral env whitelist every storm runtime builds on (storm ch 16 §1). Runnable as
a script via `if __name__ == '__main__'`. Classes: `BaseEnvTests`. Contains tests.

[`tests/test_env_whitelist.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_env_whitelist.py) · code · 6866 bytes

### test_fake_clis.py

The fake CLIs speak their protocols (storm ch 06 §1). Runnable as a script via `if __name__
== '__main__'`. Classes: `_FakeTest`, `EngineTests`. Contains tests.

[`tests/test_fake_clis.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_fake_clis.py) · code · 5614 bytes

### test_files_paths.py

Path containment for `/api/files/*` (routers/cowork_agent/files.py). Runnable as a script
via `if __name__ == '__main__'`. Classes: `FilePathContainmentTests`. Built with FastAPI.
Contains tests.

[`tests/test_files_paths.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_files_paths.py) · code · 6624 bytes

### test_frozen_surfaces.py

Frozen surfaces stay byte for byte (storm ch 05 §6, ch 06 §2, ch 17 §4; decision §0.79).
Runnable as a script via `if __name__ == '__main__'`. Classes: `FrozenSurfaceTests`.
Functions: `observe`, `shared_usage_views`, `one_usage_report`, `leaked`. Contains tests.

[`tests/test_frozen_surfaces.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_frozen_surfaces.py) · code · 10158 bytes

### test_gateway_restart.py

Gateway restart: the call returns, and the gateway it starts survives the caller. Runnable
as a script via `if __name__ == '__main__'`. Classes: `GatewayRestartRouteTests`,
`GatewayLauncherDetachTests`. Functions: `_real_gateway_present`. Contains tests.

[`tests/test_gateway_restart.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_gateway_restart.py) · code · 11362 bytes

### test_git_clone.py

git clone progress, the no-progress timeout, cancellation and error codes. Runnable as a
script via `if __name__ == '__main__'`. Classes: `ProgressParsingTests`,
`ClassificationTests`, `RunnerTests`. Functions: `failed`. Contains tests.

[`tests/test_git_clone.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_git_clone.py) · code · 10997 bytes

### test_github_cli_reuse.py

The GitHub connector reuses this machine's gh login (cli_auth): a login that already has the
scopes the Space needs is imported, never logged out and replaced by a second sign-in.
Runnable as a script via `if __name__ == '__main__'`. Classes: `ReuseTestCase`,
`ExistingLoginTests`, `ImportTests`, `StartLoginTests`, `RouteTests`. Functions: `valid`.
Built with FastAPI. Contains tests.

[`tests/test_github_cli_reuse.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_github_cli_reuse.py) · code · 9825 bytes

### test_github_pulls_and_items.py

The Issues & PRs page's Space side: the poll's richer issue rows, its pull requests, the
mirror that keeps them, and the routes the coworker page reads. Runnable as a script via `if
__name__ == '__main__'`. Classes: `FakeGitHub`, `_Env`, `QueryTests`, `PollAndMirrorTests`,
`RouteTests`, `ConflictTests`. Functions: `issue_node`, `pull_node`, `sh`. Built with
FastAPI. Contains tests.

[`tests/test_github_pulls_and_items.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_github_pulls_and_items.py) · code · 21397 bytes

### test_grok_grants.py

Python module `test_grok_grants.py`. Classes: `GrantTests`, `OwnerConsentTests`. Contains
tests.

[`tests/test_grok_grants.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_grok_grants.py) · code · 7857 bytes

### test_grok_models.py

Python module `test_grok_models.py`. Classes: `GrokModelsTest`. Functions: `_efforts`.
Contains tests.

[`tests/test_grok_models.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_grok_models.py) · code · 2361 bytes

### test_grok_usage.py

Grok Build usage over Grok's own ledger (usage.json): fresh input is the prompt minus its
cache hits, cost is ticks at 10**10 per USD (unknown when absent, never free), a forked
session's inherited turns count once, a sub-agent's session isn't counted again, and a
cancelled turn is unreported. Runnable as a script via `if __name__ == '__main__'`. Classes:
`GrokUsageTests`. Functions: `_epoch`, `_update`. Contains tests.

[`tests/test_grok_usage.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_grok_usage.py) · code · 9046 bytes

### test_grokbot_adapter.py

Focused unit tests for the Grok Bot adapter (paths, seats, sessions, HTTP). Runnable as a
script via `if __name__ == '__main__'`. Classes: `PathDiscoveryTests`, `SessionSeatTests`,
`SetupHealthTests`, `AdapterContractTests`. Functions: `_clear_grokbot_env`. Built with
FastAPI. Contains tests.

[`tests/test_grokbot_adapter.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_grokbot_adapter.py) · code · 14434 bytes

### test_grokbot_dispatcher.py

Grok Bot regressions through the real dispatcher, SSE and session routes. Runnable as a
script via `if __name__ == '__main__'`. Classes: `DispatcherTests`, `TranscriptTests`,
`CompletionTests`. Functions: `entry`. Built with FastAPI. Contains tests.

[`tests/test_grokbot_dispatcher.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_grokbot_dispatcher.py) · code · 20209 bytes

### test_grokbot_history.py

Gateway history regressions with no host files or network access. Classes: `HistoryTests`.
Functions: `row`. Built with FastAPI. Contains tests.

[`tests/test_grokbot_history.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_grokbot_history.py) · code · 8587 bytes

### test_health_route.py

`/health`. Runnable as a script via `if __name__ == '__main__'`. Classes:
`HealthRouteTests`. Contains tests.

[`tests/test_health_route.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_health_route.py) · code · 798 bytes

### test_inbox_bff.py

Python module `test_inbox_bff.py`. Runnable as a script via `if __name__ == '__main__'`.
Classes: `InboxRoutesTests`. Functions: `client`. Built with FastAPI. Contains tests.

[`tests/test_inbox_bff.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_inbox_bff.py) · code · 11044 bytes

### test_inbox_feeders_issues_connections.py

The two disk-reading inbox feeders (issues, connections) and the item `url` field. Runnable
as a script via `if __name__ == '__main__'`. Classes: `_Base`, `IssuesFeederTests`,
`ConnectionsFeederTests`, `InboxUrlFieldTests`. Functions: `iso`, `ago`, `row`. Contains
tests.

[`tests/test_inbox_feeders_issues_connections.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_inbox_feeders_issues_connections.py) · code · 23239 bytes

### test_inbox_store.py

Python module `test_inbox_store.py`. Runnable as a script via `if __name__ == '__main__'`.
Classes: `InboxStoreTests`, `InboxLocationTests`. Functions: `iso`, `item`. Contains tests.

[`tests/test_inbox_store.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_inbox_store.py) · code · 42620 bytes

### test_install_sh.py

install.sh — the functions that decide what the one-liner does. Runnable as a script via `if
__name__ == '__main__'`. Classes: `InstallShTests`. Contains tests.

[`tests/test_install_sh.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_install_sh.py) · code · 1716 bytes

### test_issue_37_gaps.py

Regression coverage for the contracts clarified in issue #37. Runnable as a script via `if
__name__ == '__main__'`. Classes: `RelativePathSuffixTests`, `CapabilityLoaderTests`,
`TarballExtractionTests`, `RestoreRouteTests`. Functions: `_add_file`, `_add_symlink`.
Contains tests.

[`tests/test_issue_37_gaps.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_issue_37_gaps.py) · code · 6873 bytes

### test_kept_check.py

`kept_check`: a CLI check kept until what it reads changes (the rule claude_code's
`describe()` keeps), shared by every adapter whose checks start a CLI; and Grok Build
reading its version, login and models through it. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `StampTest`, `KeptCheckTest`, `ForgetTest`, `KeptProbeTest`,
`AcpRuntimeTest`. Contains tests.

[`tests/test_kept_check.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_kept_check.py) · code · 13661 bytes

### test_kept_logs.py

Reading logs that are packed, plain, or both; and the writer's hold on an open one. Runnable
as a script via `if __name__ == '__main__'`. Classes: `KeptLogsTests`. Functions:
`claude_line`. Contains tests.

[`tests/test_kept_logs.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_kept_logs.py) · code · 4754 bytes

### test_launchpad_check.py

The Launchpad deploy script's check (services/launchpad/launchpad.py): reading a project's
files only, it says how deployable the project is and fills in the deploy form. Runnable as
a script via `if __name__ == '__main__'`. Classes: `CheckTestCase`, `FlowDefinitionTests`,
`StateTests`, `ParsingTests`. Built with FastAPI. Contains tests.

[`tests/test_launchpad_check.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_launchpad_check.py) · code · 18260 bytes

### test_launchpad_deploy.py

The Launchpad deploy script end to end (services/launchpad/launchpad.py): deploy, watch,
preflight, apps, link and unlink, run as the server runs them, against a fake GitHub and a
fake xo-launchpad (tests/launchpad_kit.py) with real git and real bare repositories.
Runnable as a script via `if __name__ == '__main__'`.

[`tests/test_launchpad_deploy.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_launchpad_deploy.py) · code · 49010 bytes

### test_launchpad_routes.py

The Deploy panel's routes (routers/cowork_agent/bff/deploy.py) over the deploy runs
(services/launchpad/runs.py), and "ask an agent to deploy" (services/launchpad/agent.py) on
storm's engine. Runnable as a script via `if __name__ == '__main__'`. Classes:
`RoutesTestCase`, `RouteTests`, `AnswerShapeTests`, `GuardTests`, `StreamTests`,
`GithubLoginTests`, `LaunchpadUrlTests`, `StopTests`, and 3 more. Functions: `sse`.

[`tests/test_launchpad_routes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_launchpad_routes.py) · code · 36516 bytes

### test_local_port.py

Python module `test_local_port.py`. Runnable as a script via `if __name__ == '__main__'`.
Classes: `LocalPortSelectionTests`. Contains tests.

[`tests/test_local_port.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_local_port.py) · code · 1897 bytes

### test_local_state.py

Python module `test_local_state.py`. Runnable as a script via `if __name__ == '__main__'`.
Classes: `LocalStateTests`. Contains tests.

[`tests/test_local_state.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_local_state.py) · code · 3783 bytes

### test_loop_watchdog.py

The loop watchdog names the code that blocks the event loop. Runnable as a script via `if
__name__ == '__main__'`. Classes: `LoopWatchdogTests`. Functions: `block_the_loop_for`.
Contains tests.

[`tests/test_loop_watchdog.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_loop_watchdog.py) · code · 2300 bytes

### test_modularity.py

The modularity invariant (DEVELOPING.md §6): core code never names an agent. Runnable as a
script via `if __name__ == '__main__'`. Classes: `ModularityTests`. Functions: `agents`,
`word_pattern`, `core_files`, `namings`, `scan`. Contains tests.

[`tests/test_modularity.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_modularity.py) · code · 10405 bytes

### test_no_skip_flags.py

ch 15 §8: no session XO starts runs with a CLI's skip or bypass flag, except the one the
owner chose by name: the "Dangerously Skip" permission mode (`bypass`), which on agy is its
own launch flag. Runnable as a script via `if __name__ == '__main__'`. Classes:
`NoSkipFlagTests`. Functions: `sources`. Contains tests.

[`tests/test_no_skip_flags.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_no_skip_flags.py) · code · 2768 bytes

### test_opencode_agents.py

OpenCode's agents capability: /api/agents with OpenCode as the Space agent. Classes:
`OpencodeAgentsTests`. Contains tests.

[`tests/test_opencode_agents.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_agents.py) · code · 1995 bytes

### test_opencode_config.py

Python module `test_opencode_config.py`. Functions: `spec`, `build`,
`test_auto_and_bypass_write_no_rules`, `test_reviewed_modes_ask_first_and_deny_builtins`,
`test_mcp_token_only_in_env`, `test_a_stdio_env_key_is_sanitized_like_the_server_name`,
`test_two_env_keys_that_map_to_one_variable_are_refused`,
`test_env_flags_and_no_db_override`, and 5 more. Contains tests.

[`tests/test_opencode_config.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_config.py) · code · 7107 bytes

### test_opencode_gate.py

Python module `test_opencode_gate.py`. Classes: `Plugin`. Functions: `state_root`, `run`,
`evaluate`, `allow_all`, `test_hello_activates_and_the_welcome_carries_xos_lists`,
`test_activated_times_out_without_a_plugin`, `test_evaluate_round_trip_with_message`,
`test_parallel_evaluates_answer_out_of_order`, and 9 more. Contains tests.

[`tests/test_opencode_gate.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_gate.py) · code · 9483 bytes

### test_opencode_history.py

Python module `test_opencode_history.py`. Functions: `home`, `failure`,
`test_lists_roots_newest_first`, `test_runs_include_grandchildren`,
`test_decodes_every_part_kind`, `test_pages_resume_at_the_cursor`,
`test_bad_cursor_and_unknown_id`, `test_reads_while_a_writer_holds_the_db`, and 7 more.
Contains tests.

[`tests/test_opencode_history.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_history.py) · code · 6948 bytes

### test_opencode_lifecycle.py

Python module `test_opencode_lifecycle.py`. Functions: `data_home`, `make_db`,
`test_db_path_follows_xdg`, `test_active_logins_never_reads_value`,
`test_one_state_read_opens_the_database_once`,
`test_a_failed_login_read_is_tried_again_not_kept`, `test_missing_db_is_no_login`,
`test_free_models_count_as_usable`, and 6 more. Contains tests.

[`tests/test_opencode_lifecycle.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_lifecycle.py) · code · 6438 bytes

### test_opencode_limits.py

OpenCode's plan usage, read model-free from its own usage API (the Go allowance and Console
budgets).

[`tests/test_opencode_limits.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_limits.py) · code · 5157 bytes

### test_opencode_live.py

OpenCode's real binary, opt-in: XO_TEST_OPENCODE=1 and OPENCODE_CLI_PATH; the Ollama tests
also need XO_TEST_OLLAMA_URL. Classes: `Lab`. Functions: `isolated`, `free_port`, `live`,
`call`, `test_saved_server_is_accepted_as_a_v2_provider`, `test_auto_runs_without_xo`,
`test_deny_keeps_the_turn`, `test_parallel_calls_held_together`, and 13 more. Contains
tests.

[`tests/test_opencode_live.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_live.py) · code · 15549 bytes

### test_opencode_local_models.py

Saved local servers inside OpenCode: the session config, the picker, a server that is down.
Functions: `api_models`, `home`, `up`, `save`, `config`, `installed`, `local_options`,
`catalog`, and 19 more. Contains tests.

[`tests/test_opencode_local_models.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_local_models.py) · code · 14702 bytes

### test_opencode_model_servers.py

Python module `test_opencode_model_servers.py`. Functions: `state`, `client`,
`test_detect_finds_running_servers_only`, `test_detect_skips_saved_servers`,
`test_kind_from_the_servers_own_endpoints`, `test_a_page_served_for_every_path_is_no_kind`,
`test_an_unloaded_ollama_window_is_unknown_unless_its_modelfile_sets_one`,
`test_loaded_window_wins`, and 43 more. Built with FastAPI. Contains tests.

[`tests/test_opencode_model_servers.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_model_servers.py) · code · 26246 bytes

### test_opencode_oneshot.py

OpenCode's oneshot (thread summaries): the run's argv and folders, its JSON events read, the
session deleted. Classes: `Handle`, `Launcher`, `OpencodeOneshotTests`. Functions: `event`.
Contains tests.

[`tests/test_opencode_oneshot.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_oneshot.py) · code · 7317 bytes

### test_opencode_plugin.py

Python module `test_opencode_plugin.py`. Classes: `Harness`.

[`tests/test_opencode_plugin.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_plugin.py) · code · 9584 bytes

### test_opencode_runtime.py

OpenCode's runtime: what it supports, how it opens a session, how it lists models.
Functions: `home`, `installed`, `spec`, `opened`, `test_modes_enforced_by_cli_or_hook`,
`test_coordinators_stay_in_deny_unasked`, `try_spec`,
`test_a_try_opens_with_an_agent_that_denies_more`, and 47 more. Contains tests.

[`tests/test_opencode_runtime.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_runtime.py) · code · 29119 bytes

### test_opencode_session.py

OpenCode's session: the gate's calls decided by mode, and its permission requests answered.
Classes: `Dialect`, `OpencodeCli`, `Guard`, `OpencodeSessionTests`, `OpencodeControlTests`,
`OpencodeRunTests`. Functions: `effort_option`, `child_update`, `execution`, `job`,
`evaluate`, `asked`, `text_ended`, `selected`. Contains tests.

[`tests/test_opencode_session.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_session.py) · code · 49208 bytes

### test_opencode_sessions.py

OpenCode's rows in the Sessions view: title and created time from its database, and a
directory change. Classes: `OpencodeSessionsTests`. Contains tests.

[`tests/test_opencode_sessions.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_sessions.py) · code · 3101 bytes

### test_opencode_status.py

OpenCode's models, models-status, providers-status and channels-status capabilities.

[`tests/test_opencode_status.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_status.py) · code · 5730 bytes

### test_opencode_tools.py

OpenCode's tool calls as XO's permission requests. Functions: `evaluate`, `ask`,
`test_tool_kinds`, `test_shell_carries_its_command`,
`test_paths_are_absolute_inside_the_folder`, `test_web_calls_carry_url_or_query`,
`test_mcp_tool_matches_the_longest_server_name`, `test_a_tool_of_no_server_is_other`, and 5
more. Contains tests.

[`tests/test_opencode_tools.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_tools.py) · code · 3696 bytes

### test_opencode_turn_usage.py

A turn cut by a restart keeps its tokens: OpenCode's database has every finished step's.

[`tests/test_opencode_turn_usage.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_turn_usage.py) · code · 5493 bytes

### test_opencode_usage.py

Python module `test_opencode_usage.py`. Functions: `home`, `assistant`, `read_all`,
`test_usage_reads_the_db_and_its_wal`, `test_usage_counts_each_message_once`,
`test_usage_stops_at_a_parent_cycle`,
`test_each_session_is_a_source_versioned_by_its_last_update`,
`test_a_session_gone_is_none_so_its_usage_is_kept`. Contains tests.

[`tests/test_opencode_usage.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_usage.py) · code · 4128 bytes

### test_opencode_views.py

Python module `test_opencode_views.py`. Functions: `home`, `source`,
`test_sessions_resolve_and_read_the_db`, `test_session_prompts_read_the_db`,
`test_skill_roots_follow_the_folders_opencode_loads`, `indexed`,
`test_visualizer_sees_a_new_part`, `test_a_session_indexed_later_replays_from_its_start`,
and 4 more. Contains tests.

[`tests/test_opencode_views.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opencode_views.py) · code · 8292 bytes

### test_opentelemetry_exporter.py

Python module `test_opentelemetry_exporter.py`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `TestOpenTelemetryGenAIExporter`. Contains tests.

[`tests/test_opentelemetry_exporter.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_opentelemetry_exporter.py) · code · 2748 bytes

### test_periodic.py

`services.periodic.run_forever`, the loop both background pollers run on, and the two
pollers on top of it: their log lines and their survive-a-failure, stop-on-cancel behaviour
are the ones they had. Runnable as a script via `if __name__ == '__main__'`. Classes:
`_Loop`, `RunForeverTests`, `RunForeverRecordsTests`, `ConnectionsPollerLoopTests`,
`GithubPollerLoopTests`. Functions: `_sleeps`. Contains tests.

[`tests/test_periodic.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_periodic.py) · code · 8307 bytes

### test_persona_routes.py

The agents list and import: `GET /api/personas`, `GET /api/personas/importable and POST
/api/personas/import`, and the one adapter that offers import (claude_code's
`persona_import`). Runnable as a script via `if __name__ == '__main__'`. Classes:
`ConvertTests`, `_Case`, `ListTests`, `ImportTests`. Built with FastAPI. Contains tests.

[`tests/test_persona_routes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_persona_routes.py) · code · 10384 bytes

### test_pid_keys.py

Rule 1: records about a project carry its `pid`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `_Sandbox`, `TimelineTests`, `InboxTests`. Functions: `_event`.
Contains tests.

[`tests/test_pid_keys.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_pid_keys.py) · code · 4682 bytes

### test_plugin_discovery.py

Exercise the shipped discovery script without network or Python in its PATH. Runnable as a
script via `if __name__ == '__main__'`. Classes: `PluginDiscoveryTests`. Contains tests.

[`tests/test_plugin_discovery.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_plugin_discovery.py) · code · 8244 bytes

### test_project_changes.py

What a worktree changed (services/project_files/changes, GET /changes): git's own patches,
against the merge base, without running anything the repository's config or attributes name
and without trusting its index; plus the routes around saving (the writer key, the Host
check). Runnable as a script via `if __name__ == '__main__'`. Classes: `ChangesTests`,
`RouteTests`, `ReadHostTests`. Functions: `sh`. Built with FastAPI. Contains tests.

[`tests/test_project_changes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_changes.py) · code · 26185 bytes

### test_project_clones.py

POST /api/xo-projects: name and brief, typed clone errors, and clone jobs (wait:false ->
202, GET to poll, DELETE to cancel). Runnable as a script via `if __name__ == '__main__'`.
Classes: `CloneJobTests`. Built with FastAPI. Contains tests.

[`tests/test_project_clones.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_clones.py) · code · 15247 bytes

### test_project_file_versions.py

Tests for Space's file version store, watcher, events, file ops with undo, version routes,
and /paths, /search. Runnable as a script via `if __name__ == '__main__'`. Classes: `Case`,
`MergeWindowTests`, `NoDoubleRecordTests`, `FailedWriteTests`, `StaleStateTests`,
`AttributionTests`, `WatcherRecordTests`, `CheckoutTests`, and 5 more. Functions: `sh`.
Built with FastAPI. Contains tests.

[`tests/test_project_file_versions.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_file_versions.py) · code · 51498 bytes

### test_project_files.py

Space's project files (services/project_files): the places a save may change, reading with a
version, the guarded save, undo, the edit log, and what an agent engine reads from it.
Runnable as a script via `if __name__ == '__main__'`. Classes: `ProjectCase`, `PlaceTests`,
`ReadTests`, `SaveTests`, `UndoTests`, `EditLogTests`, `WriterKeyTests`. Contains tests.

[`tests/test_project_files.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_files.py) · code · 18429 bytes

### test_project_management.py

Project management is local-only: removal never consults sharing, and it fails closed on
uncertain local state. Runnable as a script via `if __name__ == '__main__'`. Classes:
`ProjectManagementTests`. Functions: `command`. Built with FastAPI. Contains tests.

[`tests/test_project_management.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_management.py) · code · 26674 bytes

### test_project_sharing_bff.py

Python module `test_project_sharing_bff.py`. Classes: `WorkspaceIdPredicateTests`,
`RelayRoutesTests`, `ApplyServiceTests`. Functions: `client`. Built with FastAPI. Contains
tests.

[`tests/test_project_sharing_bff.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_bff.py) · code · 8254 bytes

### test_project_sharing_clone.py

Python module `test_project_sharing_clone.py`. Classes: `CloneFunctionTests`,
`AutoCloneInTickTests`. Functions: `run`. Contains tests.

[`tests/test_project_sharing_clone.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_clone.py) · code · 15345 bytes

### test_project_sharing_e2e.py

End-to-end project sharing with real git and three workspaces. Classes: `FakeSwarm`,
`ProjectSharingEndToEndTests`. Functions: `run`, `git`. Contains tests.

[`tests/test_project_sharing_e2e.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_e2e.py) · code · 11944 bytes

### test_project_sharing_git_ops.py

git_ops bounds every git call: a hung network or lock must not stall the relay, and a
missing credential fails at once instead of waiting on a prompt. Runnable as a script via
`if __name__ == '__main__'`. Classes: `GitOpsTimeoutTests`. Functions: `result`. Contains
tests.

[`tests/test_project_sharing_git_ops.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_git_ops.py) · code · 2900 bytes

### test_project_sharing_identity.py

Python module `test_project_sharing_identity.py`. Classes: `RepoIdentityTests`. Contains
tests.

[`tests/test_project_sharing_identity.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_identity.py) · code · 2027 bytes

### test_project_sharing_layout.py

Python module `test_project_sharing_layout.py`. Classes: `GitRepoDirsTests`, `ConfigTests`,
`LocalRemoteHeadTests`, `StatusSnapshotTests`. Contains tests.

[`tests/test_project_sharing_layout.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_layout.py) · code · 6366 bytes

### test_project_sharing_nudge.py

Python module `test_project_sharing_nudge.py`. Classes: `NudgeTests`. Contains tests.

[`tests/test_project_sharing_nudge.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_nudge.py) · code · 3744 bytes

### test_project_sharing_poller.py

Python module `test_project_sharing_poller.py`. Classes: `PollerTickTests`,
`WatcherPublishTests`. Functions: `run`. Contains tests.

[`tests/test_project_sharing_poller.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_poller.py) · code · 10714 bytes

### test_project_sharing_state.py

Python module `test_project_sharing_state.py`. Classes: `CommitRelayStateTests`. Contains
tests.

[`tests/test_project_sharing_state.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_state.py) · code · 6506 bytes

### test_project_sharing_status.py

Python module `test_project_sharing_status.py`. Classes: `CommitRelayStatusTests`. Contains
tests.

[`tests/test_project_sharing_status.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_sharing_status.py) · code · 4655 bytes

### test_project_tree_listing.py

Project browsing lists one level without misleading raw child counts. Runnable as a script
via `if __name__ == '__main__'`. Classes: `ProjectTreeListingTests`. Contains tests.

[`tests/test_project_tree_listing.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_project_tree_listing.py) · code · 3527 bytes

### test_pty_process.py

utils.commands.spawn_pty / PtyProcess on a real pseudo-terminal. Runnable as a script via
`if __name__ == '__main__'`. Classes: `_Harness`, `PtyProcessTests`,
`PtyProcessUvloopTests`. Functions: `_alive`, `_until_gone`. Built with FastAPI. Contains
tests.

[`tests/test_pty_process.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_pty_process.py) · code · 10756 bytes

### test_quirq_bridge.py

Runs tests/quirq/check_bridge.cjs: the quirq plugin's Space bridge (plugins/quirq/ui/space-
bridge.js) in a fake host, without a browser. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `QuirqBridgeTests`. Contains tests.

[`tests/test_quirq_bridge.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_quirq_bridge.py) · code · 816 bytes

### test_quirq_catalog.py

Python module `test_quirq_catalog.py`. Runnable as a script via `if __name__ == '__main__'`.
Classes: `QuirqCatalogTests`. Contains tests.

[`tests/test_quirq_catalog.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_quirq_catalog.py) · code · 5116 bytes

### test_quirq_plugin_server.py

The quirq plugin's MCP server (plugins/quirq/mcp/server.py): proxy policy, settings,
mentions, views and a real stdio MCP handshake. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `BridgeTests`. Functions: `load`, `fake_read_api`. Contains tests.

[`tests/test_quirq_plugin_server.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_quirq_plugin_server.py) · code · 17504 bytes

### test_quirq_space_view.py

The quirq plugin's packaging: the committed Space view and the upload ZIP. Runnable as a
script via `if __name__ == '__main__'`. Classes: `SpaceViewPackagingTests`. Functions:
`load`. Contains tests.

[`tests/test_quirq_space_view.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_quirq_space_view.py) · code · 3329 bytes

### test_quirq_state_layout.py

The machine-local state root has one folder per subject. Runnable as a script via `if
__name__ == '__main__'`. Classes: `_Sandbox`, `SampleTests`, `StorePathTests`,
`MigrationTests`, `ExampleRuleTests`, `ExampleSchemaTests`, `ExampleStoreTests`. Functions:
`_sample_folders`, `_examples`, `_rel`, `_documents`, `_strings`. Contains tests.

[`tests/test_quirq_state_layout.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_quirq_state_layout.py) · code · 15615 bytes

### test_repo_checks.py

The repo-wide checks that the old .github/workflows/tests.yml ran by hand. Runnable as a
script via `if __name__ == '__main__'`. Classes: `RepoCheckCase`, `RouteParity`,
`PluginBundles`, `SpaceUiSyntax`. Contains tests.

[`tests/test_repo_checks.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_repo_checks.py) · code · 3264 bytes

### test_root_sessions.py

Sessions started with no project (issue #146). Runnable as a script via `if __name__ ==
'__main__'`. Classes: `_Sandbox`, `IndexWriteTests`, `ReaderTests`. Functions: `_row`.
Contains tests.

[`tests/test_root_sessions.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_root_sessions.py) · code · 7020 bytes

### test_runtime_config.py

Python module `test_runtime_config.py`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `RuntimeConfigTests`, `RuntimeHealthTests`. Functions: `_manifest`.
Built with FastAPI. Contains tests.

[`tests/test_runtime_config.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_runtime_config.py) · code · 23338 bytes

### test_runtime_config_fingerprint.py

What OpenCode and grok processes sign in with, as a digest (their `login_fingerprint`): it
moves when a login, key or model server changes, never on a token refresh, and names no
credential. Runnable as a script via `if __name__ == '__main__'`. Classes: `Temp`,
`OpencodeTests`, `GrokTests`. Contains tests.

[`tests/test_runtime_config_fingerprint.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_runtime_config_fingerprint.py) · code · 4647 bytes

### test_runtime_conformance.py

Conformance: every runtime, run against its fake CLI, behaves as its `check()` and feature
list say (storm ch 01 §7, ch 06 §2). Runnable as a script via `if __name__ == '__main__'`.
Classes: `Binding`, `ConformanceTests`, `FamilyProblemsTests`, `SessionConformanceTests`,
`TranscriptConformanceTests`, `TranscriptProblemsTests`, `EventOrderTests`.

[`tests/test_runtime_conformance.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_runtime_conformance.py) · code · 51633 bytes

### test_runtime_contract.py

The runtime contract's shape (storm ch 01; its rules in §2, amendments §9A). Runnable as a
script via `if __name__ == '__main__'`. Classes: `ImportTests`, `DataTests`,
`ModelInfoTests`, `EventTests`, `SupportTests`, `ProtocolTests`. Functions:
`_contract_dataclasses`. Contains tests.

[`tests/test_runtime_contract.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_runtime_contract.py) · code · 12152 bytes

### test_runtime_facts.py

Runtimes into storm: each runtime's CLI as an advisory fact, read locally or on request; a
change recorded as `runtimes.changed`, recycling the project coordinators it concerns and
told at their next turn; aliases; the first signed-in runtime as the default. Runnable as a
script via `if __name__ == '__main__'`.

[`tests/test_runtime_facts.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_runtime_facts.py) · code · 13353 bytes

### test_runtime_lifecycle.py

The runtime lifecycle engine on fake CLIs: device-code sign-in, jobs, state, and the guard
on what `lifecycle/` may import (test_modularity keeps it agent-free). Runnable as a script
via `if __name__ == '__main__'`. Classes: `Fake`, `SignInTest`, `AttachTest`,
`PasteCodeTest`, `JobTest`, `StateTest`, `GuardTest`. Functions: `_url`, `_next`, `_frame`,
`_event`, `_imports`. Contains tests.

[`tests/test_runtime_lifecycle.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_runtime_lifecycle.py) · code · 28989 bytes

### test_runtime_model_servers.py

Python module `test_runtime_model_servers.py`. Classes: `Fake`. Functions: `fake`, `client`,
`test_get_lists_saved_and_found`, `test_runtime_without_the_capability_is_404`,
`test_unknown_runtime_is_the_registrys_refusal`, `test_foreign_origin_is_refused`,
`test_non_json_put_is_415`, `test_service_error_keeps_status_and_message`, and 3 more. Built
with FastAPI. Contains tests.

[`tests/test_runtime_model_servers.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_runtime_model_servers.py) · code · 4847 bytes

### test_runtime_signed_in_email.py

Each runtime's signed-in email, read from its own files: only for the CLI's own login, never
with a key over it. Runnable as a script via `if __name__ == '__main__'`. Classes: `Temp`,
`ClaudeTest`, `CodexTest`, `GrokTest`. Functions: `_jwt`. Contains tests.

[`tests/test_runtime_signed_in_email.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_runtime_signed_in_email.py) · code · 6222 bytes

### test_runtime_surfaces.py

Every runtime's surfaces on every Space: remote control, usage, composed oauth and the
agents set up at boot. Runnable as a script via `if __name__ == '__main__'`. Classes:
`RemoteControlTests`, `UsageTests`, `OauthTests`, `LocalAgentsTests`. Functions:
`_installed`, `_client`. Built with FastAPI. Contains tests.

[`tests/test_runtime_surfaces.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_runtime_surfaces.py) · code · 13102 bytes

### test_safe_read.py

State files are read whole only when they are small regular files. Runnable as a script via
`if __name__ == '__main__'`. Classes: `ReadTextGuardedTests`,
`SchedulerRefusesDevicesTests`. Contains tests.

[`tests/test_safe_read.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_safe_read.py) · code · 3299 bytes

### test_schedule_rule.py

Calendar rules in a named time zone (`utils/schedule_rule`): when they run, across the clock
changes, and how they read. Runnable as a script via `if __name__ == '__main__'`. Classes:
`NextTests`, `DescribeTests`, `ValidateTests`. Functions: `utc`. Contains tests.

[`tests/test_schedule_rule.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_schedule_rule.py) · code · 7362 bytes

### test_scheduler.py

Tests for utils/commands/scheduler.py. Runnable as a script via `if __name__ == '__main__'`.
Classes: `SchedulerTests`. Functions: `_cmd`, `_job`, `_at`. Contains tests.

[`tests/test_scheduler.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_scheduler.py) · code · 27991 bytes

### test_scheduler_agent.py

The scheduler's `agent` kind (storm design ch 10 §4.5, ch 12 §9, ch 17 §2.8), with a runner
the test controls: what storm registers at its boot is tested in `tests/test_storm_jobs.py`.
Runnable as a script via `if __name__ == '__main__'`. Classes: `Runner`, `AgentKindTests`,
`AgentRouteTests`. Functions: `_at`, `_agent`. Built with FastAPI. Contains tests.

[`tests/test_scheduler_agent.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_scheduler_agent.py) · code · 17117 bytes

### test_scheduler_api.py

HTTP mapping for routers/schedules.py. Runnable as a script via `if __name__ == '__main__'`.
HTTP routes: `GET /probe`. Classes: `SchedulerApiTests`. Functions: `_payload`. Built with
FastAPI. Contains tests.

[`tests/test_scheduler_api.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_scheduler_api.py) · code · 13188 bytes

### test_schedules_agent_jobs.py

`/api/schedules` for agent jobs: list and open them, run one now, read its runs and delete
it, all from storm's timers; what a run hands back recorded on its job; a job's agent
(`persona`) at each fire; the person's default time zone. Classes: `ApiTestCase`,
`ListAndOpenTests`, `RunNowTests`, `DeleteTests`, `RunsTests`, `PersonaAtFireTests`,
`TimeZoneTests`. Built with FastAPI. Contains tests.

[`tests/test_schedules_agent_jobs.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_schedules_agent_jobs.py) · code · 20847 bytes

### test_session_mounts.py

Python module `test_session_mounts.py`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `SessionMountTests`. Contains tests.

[`tests/test_session_mounts.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_session_mounts.py) · code · 2923 bytes

### test_session_telemetry_unknown.py

Session telemetry says when a figure is unknown: the validator passes a source's `null`
through (an absent figure still reads 0, as before), the merge sums known figures and flags
the rest. Runnable as a script via `if __name__ == '__main__'`. Classes: `ValidatorTests`.
Functions: `_payload`, `_runtime`. Contains tests.

[`tests/test_session_telemetry_unknown.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_session_telemetry_unknown.py) · code · 3824 bytes

### test_session_transcript.py

Python module `test_session_transcript.py`. Classes: `BuildTranscriptTests`,
`TranscriptRouteTests`. Functions: `part`, `msg`. Built with FastAPI. Contains tests.

[`tests/test_session_transcript.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_session_transcript.py) · code · 5101 bytes

### test_setup_status.py

Setup verifies identity without minting sessions or exposing credentials. Runnable as a
script via `if __name__ == '__main__'`. Classes: `SetupStatusTests`. Built with FastAPI.
Contains tests.

[`tests/test_setup_status.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_setup_status.py) · code · 13632 bytes

### test_skill_inventory.py

A project's skills as its runtimes load them, linking a skill into each runtime, and catalog
installs into a project (``GET /api/xo-projects/{project_id}/skills`, skill_installer`,
`skill_catalog`). Runnable as a script via `if __name__ == '__main__'`. Classes: `_Sandbox`,
`ListingTests`, `RuntimesTests`, `RouteTests`, `LinkTests`, `CatalogScopeTests`. Functions:
`write_skill`. Built with FastAPI. Contains tests.

[`tests/test_skill_inventory.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_skill_inventory.py) · code · 14189 bytes

### test_skill_sources.py

Skills from a GitHub repo: preview (a faked shallow clone, no network), then install from
that same clone (`skill_sources`). Runnable as a script via `if __name__ == '__main__'`.
Classes: `ParseRepoTests`, `_Sandbox`, `PreviewTests`, `InstallRefusalTests`, `EscapeTests`,
`InstallTests`. Functions: `write_skill`, `two_skills`. Contains tests.

[`tests/test_skill_sources.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_skill_sources.py) · code · 13362 bytes

### test_space_activity_views.py

Activity transforms and lifecycle run with isolated reads and fake timers. Runnable as a
script via `if __name__ == '__main__'`. Classes: `ActivityViewTests`. Contains tests.

[`tests/test_space_activity_views.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_activity_views.py) · code · 17557 bytes

### test_space_atlas_lifecycle.py

Atlas projection requests cannot reload or reclaim another UI page. Runnable as a script via
`if __name__ == '__main__'`. Classes: `AtlasLifecycleTests`. Contains tests.

[`tests/test_space_atlas_lifecycle.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_atlas_lifecycle.py) · code · 5891 bytes

### test_space_commands.py

Setup commands: manual scheduling, persisted results and local-only controls. Classes:
`SpaceCommandsTests`. Built with FastAPI. Contains tests.

[`tests/test_space_commands.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_commands.py) · code · 14930 bytes

### test_space_connections.py

The Inbox and Connectors views name no agent: agent-specific code lives only under an
adapter's own folders (AGENTS.md, "Agent-modular architecture"). Runnable as a script via
`if __name__ == '__main__'`. Classes: `AgentNeutralViewsTests`. Contains tests.

[`tests/test_space_connections.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_connections.py) · code · 829 bytes

### test_space_dashboard.py

Python module `test_space_dashboard.py`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `CategorizedGraphTests`. Contains tests.

[`tests/test_space_dashboard.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_dashboard.py) · code · 4341 bytes

### test_space_file_history.py

The previewer's version picker: the /file-history + /file?commit= backend. Runnable as a
script via `if __name__ == '__main__'`. Classes: `RepoFixture`, `FileGitHistoryTests`,
`ReadFileAtCommitTests`. Functions: `git`. Contains tests.

[`tests/test_space_file_history.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_file_history.py) · code · 10847 bytes

### test_space_foundation.py

The Space foundation under `services/inbox and services/connections`: the file primitives in
`services/storage` (and the aliases at their former paths), `services/timestamps,
services/errors` with its BFF glue in `routers/cowork_agent/bff/errors.py`, and the new-
events listener registry that replaced the connections -> inbox import. Runnable as a script
via `if __name__ == '__main__'`.

[`tests/test_space_foundation.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_foundation.py) · code · 8658 bytes

### test_space_git_facts_cache.py

The overview's git-facts cache is reused only while history and settings are unchanged, and
matches a fresh scan. Runnable as a script via `if __name__ == '__main__'`. Classes:
`GitFactsCacheTests`. Contains tests.

[`tests/test_space_git_facts_cache.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_git_facts_cache.py) · code · 6077 bytes

### test_space_index_counts.py

Indexed counts stay truthful when the graph omits scanned files. Runnable as a script via
`if __name__ == '__main__'`. Classes: `SpaceIndexCountsTests`, `WorkspaceCountsClientTests`.
Contains tests.

[`tests/test_space_index_counts.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_index_counts.py) · code · 8220 bytes

### test_space_inline_sharing.py

Run the real inline sharing component against a small DOM and fake fetch. Runnable as a
script via `if __name__ == '__main__'`. Classes: `InlineSharingTests`. Contains tests.

[`tests/test_space_inline_sharing.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_inline_sharing.py) · code · 11518 bytes

### test_space_jobs.py

Space UI jobs: plain-language schedules map onto the scheduler's fields. Runnable as a
script via `if __name__ == '__main__'`. Classes: `SpaceJobsTests`. Contains tests.

[`tests/test_space_jobs.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_jobs.py) · code · 6252 bytes

### test_space_navigation.py

Exercise real section definitions, view factories and the registry under Node. Runnable as a
script via `if __name__ == '__main__'`. Classes: `SpaceNavigationTests`. Contains tests.

[`tests/test_space_navigation.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_navigation.py) · code · 15839 bytes

### test_space_pr97_ui.py

PR #97 frontend fixes, checked by behaviour under node (skipped when node is not installed):
the pure core helpers, the Connectors Polling drawer and account label driven through the
view's own click listener over a DOM stub (paint order, the paint after Save, one drawer at
a time), plus the cache rule that every loaded asset is stamped or mapped by the import map.
Runnable as a script via `if __name__ == '__main__'`.

[`tests/test_space_pr97_ui.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_pr97_ui.py) · code · 33117 bytes

### test_space_preview_navigation.py

Exercise the preview's Projects navigation and atlas reload handoff. Runnable as a script
via `if __name__ == '__main__'`. Classes: `PreviewNavigationTests`. Contains tests.

[`tests/test_space_preview_navigation.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_preview_navigation.py) · code · 13008 bytes

### test_space_project_download.py

/api/xo-projects/{id}/download: one file's bytes as an attachment. Runnable as a script via
`if __name__ == '__main__'`. Classes: `ProjectDownloadTests`. Built with FastAPI. Contains
tests.

[`tests/test_space_project_download.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_project_download.py) · code · 6367 bytes

### test_space_project_image.py

/api/xo-projects/{id}/image: one image's bytes for the image viewer. Runnable as a script
via `if __name__ == '__main__'`. Classes: `ProjectImageTests`. Built with FastAPI. Contains
tests.

[`tests/test_space_project_image.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_project_image.py) · code · 4406 bytes

### test_space_project_pins.py

Project pins share browser-local state without requiring a DOM or server. Runnable as a
script via `if __name__ == '__main__'`. Classes: `ProjectPinsTests`. Contains tests.

[`tests/test_space_project_pins.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_project_pins.py) · code · 7541 bytes

### test_space_project_root.py

The Projects root picker can read and navigate without booting an atlas. Runnable as a
script via `if __name__ == '__main__'`. Classes: `ProjectRootTests`. Contains tests.

[`tests/test_space_project_root.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_project_root.py) · code · 12688 bytes

### test_space_restart.py

Restart modes, HTTP controls and the native runner surviving its parent. Classes:
`RestartModeTests`, `RestartRouteTests`, `ManagedRestartTests`,
`NativeRestartIntegrationTests`. Functions: `_processes_started_in`. Built with FastAPI.
Contains tests.

[`tests/test_space_restart.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_restart.py) · code · 17167 bytes

### test_space_self_update.py

Git-backed self-update (Setup tab · 04 Version). Runnable as a script via `if __name__ ==
'__main__'`. Classes: `SelfUpdateTests`. Functions: `_git_env`. Contains tests.

[`tests/test_space_self_update.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_self_update.py) · code · 4824 bytes

### test_space_sessions.py

Python module `test_space_sessions.py`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `SpaceSessionsUiTests`, `CombinedSessionsTests`, `SessionPromptTests`.
Contains tests.

[`tests/test_space_sessions.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_sessions.py) · code · 7293 bytes

### test_space_sharing_drafts.py

Sharing refresh and failed requests retain the current form state. Runnable as a script via
`if __name__ == '__main__'`. Classes: `SharingDraftTests`. Contains tests.

[`tests/test_space_sharing_drafts.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_sharing_drafts.py) · code · 5723 bytes

### test_space_subpage_controllers.py

Shared Agents/Inbox controllers retain state across registered subpages. Runnable as a
script via `if __name__ == '__main__'`. Classes: `SpaceSubpageControllerTests`. Contains
tests.

[`tests/test_space_subpage_controllers.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_subpage_controllers.py) · code · 10298 bytes

### test_space_timeline_events.py

The Space timeline carries every event a project timeline does. Runnable as a script via `if
__name__ == '__main__'`. Classes: `_Sandbox`, `TodoEventTests`, `WorkitemEventTests`,
`SinkTests`. Contains tests.

[`tests/test_space_timeline_events.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_timeline_events.py) · code · 4496 bytes

### test_space_timeline_modes.py

Timeline "By file / By project" modes. Runnable as a script via `if __name__ == '__main__'`.
Classes: `AggregateHistoryTests`, `GitFactsHistoryTests`, `GitOnlyDatesTests`. Functions:
`_repo_builder`. Contains tests.

[`tests/test_space_timeline_modes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_timeline_modes.py) · code · 8339 bytes

### test_space_timeline_summary.py

Timeline summaries report selected data in the visible date window. Classes:
`TimelineSummaryTests`. Contains tests.

[`tests/test_space_timeline_summary.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_timeline_summary.py) · code · 3337 bytes

### test_space_toolbar.py

Exercise toolbar ownership and lazy view activation under Node. Classes:
`SpaceToolbarTests`. Contains tests.

[`tests/test_space_toolbar.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_toolbar.py) · code · 12669 bytes

### test_space_ui_project_actions.py

Refresh and project-form handoffs use the completed, current activation. Runnable as a
script via `if __name__ == '__main__'`. Classes: `ProjectActionTests`. Contains tests.

[`tests/test_space_ui_project_actions.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_ui_project_actions.py) · code · 12051 bytes

### test_space_view_search.py

Exercise contextual view searches against the real view modules. Classes:
`SpaceViewSearchTests`. Contains tests.

[`tests/test_space_view_search.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_view_search.py) · code · 11430 bytes

### test_space_wiki.py

Python module `test_space_wiki.py`. Runnable as a script via `if __name__ == '__main__'`.
Classes: `SpaceWikiTests`. Contains tests.

[`tests/test_space_wiki.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_space_wiki.py) · code · 11251 bytes

### test_stamped_output.py

Python module `test_stamped_output.py`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `StampedLinesTests`. Contains tests.

[`tests/test_stamped_output.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_stamped_output.py) · code · 2146 bytes

### test_storage_layout.py

The state root's folders, and a store that adopts its own old file. Runnable as a script via
`if __name__ == '__main__'`. Classes: `_Sandbox`, `FolderTests`, `UsageWatermarkTests`.
Contains tests.

[`tests/test_storage_layout.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storage_layout.py) · code · 3335 bytes

### test_storage_migrations.py

Moving the state root's files from where earlier releases kept them. Runnable as a script
via `if __name__ == '__main__'`. Classes: `_Sandbox`, `MigrateTests`, `CommandLogTests`.
Contains tests.

[`tests/test_storage_migrations.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storage_migrations.py) · code · 13021 bytes

### test_storm_acceptance.py

Incident acceptance flows through the real engine with subscription-free fake CLIs. Classes:
`GoalIncidentTests`, `LoadTests`, `LoadPreflightTests`. Contains tests.

[`tests/test_storm_acceptance.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_acceptance.py) · code · 5725 bytes

### test_storm_advisory_feed.py

The engine tells the space advisory what its turns see: each rate-limit event, each turn's
numbers at its end, and the process each session runs in until it closes, each under the
session's agent and the login it started on (the advisory's names, never storm's pool id).
Runnable as a script via `if __name__ == '__main__'`. Classes: `EngineFeedTests`. Functions:
`unified`. Contains tests.

[`tests/test_storm_advisory_feed.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_advisory_feed.py) · code · 6194 bytes

### test_storm_attachments.py

Files the owner attaches to a message (hub #30): the upload and read routes, what they
refuse, the message that names them, what each agent is handed, forwarding, the sweep, and
the read policy. Runnable as a script via `if __name__ == '__main__'`. Classes:
`_Attachments`, `UploadTests`, `MessageTests`, `SweepTests`, `ImageInputTests`,
`ReadPolicyTests`. Contains tests.

[`tests/test_storm_attachments.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_attachments.py) · code · 18725 bytes

### test_storm_audit.py

`scripts/storm_audit.py`, the storm rebuild's baseline: it reads the measures off a store
and never writes to it (Step 0). Runnable as a script via `if __name__ == '__main__'`.
Classes: `_AuditDay`, `AuditTests`. Contains tests.

[`tests/test_storm_audit.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_audit.py) · code · 8658 bytes

### test_storm_authority.py

Invented founder citations and XO envelopes cannot acquire authority. Classes:
`ScannerTests`, `CitationTests`, `EnvelopeFlowTests`. Contains tests.

[`tests/test_storm_authority.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_authority.py) · code · 3603 bytes

### test_storm_catalog.py

The catalog's one per-model rule: a model takes the efforts it lists, a picked model is
kept, the CLI's own-choice row and None run no model, and an alias resolves to its model
everywhere.

[`tests/test_storm_catalog.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_catalog.py) · code · 7814 bytes

### test_storm_catchup.py

What a person catching up reads (v2): a thread's events with their times, the chat's seen
mark, and a thread's summary and git state on its view. Classes: `CatchUpTests`. Contains
tests.

[`tests/test_storm_catchup.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_catchup.py) · code · 6885 bytes

### test_storm_chats.py

Storm's chats beyond the PoC flows (design ch 11, ch 17 §2.2, §2.6): the routes' shapes, the
router's setting and decision models, a project made on the person's Allow, new projects
announced, pins, pauses and memory. Classes: `ChatRouteTests`, `RouterTests`,
`DecisionRoutingTests`, `ProjectCreationTests`, `PauseTests`, `PermissionSettingTests`,
`LivePermissionTests`. Functions: `_choice`, `_request`. Contains tests.

[`tests/test_storm_chats.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_chats.py) · code · 41162 bytes

### test_storm_chats_failures.py

Storm's conversation under failure and races (design ch 11 §2, §3.1, §5, §6.2, §9, §16.2;
sedc 09 #12): when an input ends, which calls answer it, a pause on an idle thread, a
coordinator recycled only between inputs, a decision model's routing that survives a retry
and a restart, and a project created under the name its folder gets.

[`tests/test_storm_chats_failures.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_chats_failures.py) · code · 43820 bytes

### test_storm_chats_flows.py

The PoC's flows on the fake claude CLI, through storm's routes and the real `xo_comms`
endpoint (design ch 11 §12; ch 18 §8: "workspace → project → thread, the reply gate,
resolve/reopen, hops"). Classes: `FlowTestCase`, `WorkspaceFlowTests`, `GateTests`,
`SecondThreadFlowTests`, `ThreadFlowTests`, `RecycleTests`. Functions: `start`,
`next_input`, `done`. Contains tests.

[`tests/test_storm_chats_flows.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_chats_flows.py) · code · 23598 bytes

### test_storm_chats_units.py

The conversation's pure pieces (design ch 11 §4, §6.2, §7.3): envelopes with their escaping,
the handoff, and the card rule. Classes: `EnvelopeTests`, `CardTests`. Functions: `row`.
Contains tests.

[`tests/test_storm_chats_units.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_chats_units.py) · code · 6200 bytes

### test_storm_cited_files.py

Shared files (no upload id) cited by a coordinator render and travel like uploads; failures
hide their message. Classes: `_Shared`, `LocationTests`, `CitedSharedFileTests`,
`ServerErrorTests`. Contains tests.

[`tests/test_storm_cited_files.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_cited_files.py) · code · 10520 bytes

### test_storm_comms.py

`xo_comms` (storm design ch 12): the endpoint and its tokens, each role's tools, the lines
of talk, one transaction per call, and each tool's effect. Classes: `TokenTests`,
`RoleTableTests`, `RoleTests`, `LinesOfTalkTests`, `ThreadControlTests`, `OwnerToolTests`,
`ConversationHookTests`, `FenceTests`, and 2 more. Contains tests.

[`tests/test_storm_comms.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_comms.py) · code · 98649 bytes

### test_storm_composio.py

Composio in a plain chat on storm (owner §0.108; ch 10 §4.1): the stored spec names it only;
when the process starts it becomes exactly the entry today's per-turn `--mcp-config` file
held, behind the same gate (a Composio key configured), or is left out. Runnable as a script
via `if __name__ == '__main__'`. Classes: `FilledTests`, `EngineStartTests`. Functions:
`spec`. Contains tests.

[`tests/test_storm_composio.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_composio.py) · code · 5963 bytes

### test_storm_continuation.py

Continuing a thread's work in a new linked thread (mixed-runtime plan, step 9):
`chats/continuation.py` and the coordinator's tool. Classes: `ContinueTests`,
`SnapshotTests`. Functions: `sh`. Contains tests.

[`tests/test_storm_continuation.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_continuation.py) · code · 11080 bytes

### test_storm_control.py

Control inside a running turn (plan W3's plumbing): the XO process marker on every process a
session starts, the sweep that finds and stops what carries it (real child processes,
pidfds, start times), and `Engine.halt` on the fake claude CLI: interrupt, release, sweep,
one event. Runnable as a script via `if __name__ == '__main__'`.

[`tests/test_storm_control.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_control.py) · code · 22212 bytes

### test_storm_decision_models.py

Decision models for storm's router (design ch 11 §3, §14.3; §0.81): Sage
(`decision_models/levanto) and Jev (decision_models/jev`) behind one interface, keys only in
`router.env`, and the router's decision from their answers (the PoC's tests, on storm's key
store). Classes: `_StateRoot`, `KeyStoreTests`, `ClientTests`, `ProviderTests`,
`DecideTests`. Contains tests.

[`tests/test_storm_decision_models.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_decision_models.py) · code · 14125 bytes

### test_storm_engine.py

Storm's session engine on the fake claude CLI (design ch 07; ch 18 §2's proof for PR 7): one
turn end to end, idle release at 10 minutes, Stop, hold and answer, park and wake, epochs
fencing a stale process, boot recovery, wake idempotency and batching, the admission gates.
Runnable as a script via `if __name__ == '__main__'`.

[`tests/test_storm_engine.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_engine.py) · code · 61348 bytes

### test_storm_engine_failures.py

"""Storm's engine on its failure paths, and the seams PR 8 and PR 9 use (the PR 7 review's
must-fixes, should-fixes and seams). Contains tests.

[`tests/test_storm_engine_failures.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_engine_failures.py) · code · 87821 bytes

### test_storm_engine_inputs.py

Storm's engine: an input ends at the runtime's `SessionIdle`, not when the engine sees no
turn running (storm PR 20; ch 07 §2, §4.2, §5.2, §7, §8; ch 01 §5.2; ch 02 §4.3). Runnable
as a script via `if __name__ == '__main__'`. Classes: `Case`, `GapTests`,
`WorkerRunningTests`, `HeldCheck`, `LookAgainBeforeSendTests`, `StopInTheGapTests`,
`MissedIdleTests`, `EndTests`, and 1 more.

[`tests/test_storm_engine_inputs.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_engine_inputs.py) · code · 25157 bytes

### test_storm_engine_native_recovery.py

An allocated native id may be replaced only before any input could reach it. Classes:
`NativeSession`, `MissingRuntime`, `RecoveryTests`. Contains tests.

[`tests/test_storm_engine_native_recovery.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_engine_native_recovery.py) · code · 9503 bytes

### test_storm_engine_routes.py

Storm's first routes (ch 17 §2.1, §2.7; sedc 09 #9): /api/chat/status, /api/chat/sessions*,
/api/chat/runtimes*. Runnable as a script via `if __name__ == '__main__'`. Classes:
`NoEffortChange`, `RouteTests`. Functions: `app`. Built with FastAPI. Contains tests.

[`tests/test_storm_engine_routes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_engine_routes.py) · code · 15942 bytes

### test_storm_event_indexes.py

The reads that ask for one type in one chat or one session, and the replay page, go straight
to their events through an index (store v9) instead of walking every event of the chat, the
session or the whole log. Runnable as a script via `if __name__ == '__main__'`. Classes:
`_Explained`, `_Store`, `EventIndexTests`. Functions: `plan`. Contains tests.

[`tests/test_storm_event_indexes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_event_indexes.py) · code · 4502 bytes

### test_storm_health.py

A runtime's health (`storm/health.py`): usable now, and why not. Runnable as a script via
`if __name__ == '__main__'`. Classes: `FakeRuntime`, `HealthTests`. Functions: `pools`.
Contains tests.

[`tests/test_storm_health.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_health.py) · code · 7693 bytes

### test_storm_inline_media.py

Inline media (xo-coworker's chat proposal §1, §13): an image's size and tint for the
person's uploads and for what agents share, shared files placed for display, and an agent's
message carrying what its turn shared. Runnable as a script via `if __name__ == '__main__'`.
Classes: `ImageInfoTests`, `InlineMediaTests`. Functions: `png`. Contains tests.

[`tests/test_storm_inline_media.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_inline_media.py) · code · 8414 bytes

### test_storm_integrity.py

The integrity check on disk (design ch 16 §2.1–§2.2; S16-2, the watched-path corpus): real
git in temp repositories, no engine and no model. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `Case`, `WorktreeCorpus`, `GitOwnCorpus`, `MainCheckout`, `Unwatched`,
`Snapshots`, `Reports`, `Failures`, and 2 more. Functions: `write`. Contains tests.

[`tests/test_storm_integrity.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_integrity.py) · code · 42272 bytes

### test_storm_integrity_engine.py

The integrity check in the engine's life (design ch 16 §2.3–§2.4; owner §11.2) on the fake
claude CLI, with the real review queue and conversation, the worktrees' preparer and a real
temp git project. Runnable as a script via `if __name__ == '__main__'`. Classes: `Case`,
`ThreadTests`, `PlainAndCoordinatorTests`. Functions: `started`, `turn`, `writes_settings`,
`write_file`. Contains tests.

[`tests/test_storm_integrity_engine.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_integrity_engine.py) · code · 28168 bytes

### test_storm_intent.py

The founder's Stop and pause, kept on every path (plan W2; w2-w3 design §3, §4, §6): the
wake gate, the comms tools, admission, session creation, the founder's acts and routes, and
the replaced session's stuck answers. Runnable as a script via `if __name__ == '__main__'`.
Classes: `EngineCase`, `StopTests`, `ResumeTests`, `SuccessorTests`, `RouteTests`,
`ThreadCase`, `StoppedThreadTests`, `PausedChatTests`, and 2 more.

[`tests/test_storm_intent.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_intent.py) · code · 27600 bytes

### test_storm_jobs.py

Agent jobs (storm design ch 10 §4.5, ch 11 §7.1, §14.6, ch 12 §5.8, ch 17 §2.8; §0.44,
§0.51, §0.107; w5-w7-design W6): each one a timer that storm's timer loop fires, the job
tools, the `create_job` review item and its decision, and the move of the scheduler's agent
jobs into timers. Classes: `JobsTestCase`, `RunTests`, `PersonJobTests`, `ToolTests`,
`CalendarTests`, `TimeZoneSettingTests`, `MoveTests`, `FlowTests`.

[`tests/test_storm_jobs.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_jobs.py) · code · 62254 bytes

### test_storm_keeper.py

A goal gets one recovery attempt per progress change, including across restarts. Classes:
`KeeperTests`. Contains tests.

[`tests/test_storm_keeper.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_keeper.py) · code · 7416 bytes

### test_storm_limits.py

The usage-limit card (`chats/limits.py`, mixed-runtime plan step 8). Classes:
`LimitCardTests`. Functions: `request`. Contains tests.

[`tests/test_storm_limits.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_limits.py) · code · 6395 bytes

### test_storm_made.py

What a chat's threads made: what they shared or submitted (but code) becomes Made items,
never what a turn wrote, a reply linked or a branch; the person pins and removes them, a
gone file says when, and what a thread handed over is copied under .xo/made/ before its
worktree goes. Runnable as a script via `if __name__ == '__main__'`. Classes: `LinkTests`,
`MadeTests`, `CopyOnRemovalTests`. Functions: `_note`. Contains tests.

[`tests/test_storm_made.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_made.py) · code · 14736 bytes

### test_storm_notices.py

Space advisory memory notices: one per crossing, to the workspace coordinator only. Classes:
`CrossingTests`, `NoticeTests`. Contains tests.

[`tests/test_storm_notices.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_notices.py) · code · 4890 bytes

### test_storm_paid.py

Paid usage under the founder's intent (plan W2b; w2-w3 design §3.4, §5): one source of usage
facts (the space advisory), the paid gate at 100 %, the threshold watcher, the founder's
paid mode, and the paid question's Continue and Wait, each answered for its window only.
Runnable as a script via `if __name__ == '__main__'`.

[`tests/test_storm_paid.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_paid.py) · code · 37310 bytes

### test_storm_permission_modes.py

Python module `test_storm_permission_modes.py`. Classes: `PermissionModeTests`. Contains
tests.

[`tests/test_storm_permission_modes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_permission_modes.py) · code · 5940 bytes

### test_storm_person_edits.py

Storm reads Space's edit log (owner's choice B): a new turn starts with a note naming the
files the person changed in Files since the session's last turn; input added to a running
turn, and a turn with nothing new, carry none; a note that fails never holds a turn back.
Runnable as a script via `if __name__ == '__main__'`. Classes: `NoteTextTests`,
`EngineTests`, `IntegrityTests`. Functions: `started`, `turn`. Contains tests.

[`tests/test_storm_person_edits.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_person_edits.py) · code · 6370 bytes

### test_storm_personas.py

Agents a person defines (storm/personas.py), and their two folders in the project-files
code: a project's `.xo/agents/` and the Space's `~/.quirq/agents/ under SPACE_ID`. Runnable
as a script via `if __name__ == '__main__'`. Classes: `_Case`, `ParseTests`, `FolderTests`,
`ProjectFilesTests`, `FileRouteTests`. Functions: `agent`. Contains tests.

[`tests/test_storm_personas.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_personas.py) · code · 13215 bytes

### test_storm_personas_runs.py

Agents in runs (and the try preset): a thread works as an agent and records it on its root
message, continuation keeps it, agents propose agents through a card the owner approves, and
a try runs read-only. Classes: `PersonaRunsTestCase`, `RunTests`, `ContinuationTests`,
`ProposeTests`. Functions: `_request`. Contains tests.

[`tests/test_storm_personas_runs.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_personas_runs.py) · code · 12820 bytes

### test_storm_plain_chat.py

Plain chat on storm through `/api/chat` (storm PR 19; ch 17 §2.1, §3; ch 10 §4.1; owner
§0.108, §0.109; sedc 09 #6, #12), on the fake claude CLI: create and continue, add / now /
409, abort, active, a paused session resumed, a retried `client_id`, a pre-switch chat
continued, the folder rule, the model rule, Composio in the process's MCP config and not in
the store, and the branch itself: an agent without a runtime never reaches storm, and claude

[`tests/test_storm_plain_chat.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_plain_chat.py) · code · 45677 bytes

### test_storm_policy.py

The policy engine's pieces (storm ch 15 §2–§4, ch 16 §2.1): the parser's refusals, where a
path lands, rules and their limits, the order of checks, grants, coordinators, and failing
closed. Runnable as a script via `if __name__ == '__main__'`. Classes: `_Tree`,
`ParserTests`, `ActionHashTests`, `SedScriptTests`, `OptionsTests`, `PlacesTests`,
`RuleTests`, `OrderTests`, and 2 more. Contains tests.

[`tests/test_storm_policy.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_policy.py) · code · 36618 bytes

### test_storm_policy_corpus.py

The policy corpus (storm ch 15 §2.2; R4): every bypass form of R-E F6/F7 lands at "ask" or
higher, unparseable means ask, protected paths are denied whatever the rules say, and XO's
default rules allow routine work. Runnable as a script via `if __name__ == '__main__'`.
Classes: `CorpusTests`. Functions: `rule_from`, `run`. Contains tests.

[`tests/test_storm_policy_corpus.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_policy_corpus.py) · code · 3801 bytes

### test_storm_presets.py

Storm's presets (design ch 10): each preset's spec, read against a runtime's feature list
and checked by its runtime, never by its name. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `PresetSpecTests`, `PluggableTests`, `FingerprintTests`, `_Persona`,
`TryAndPersonaTests`. Functions: `acp_line_for`, `acp_bypassed`, `opencode_line`,
`opencode_bypassed`, `ctx`, `build`. Contains tests.

[`tests/test_storm_presets.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_presets.py) · code · 24161 bytes

### test_storm_project_removal.py

Removing a project through XO while its threads work, on the fake claude CLI and a real temp
git project: its work is stopped before the erase, its chat is retired after it, and a
removal that doesn't happen lets it go on. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `ProjectRemovalTests`. Contains tests.

[`tests/test_storm_project_removal.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_project_removal.py) · code · 4105 bytes

### test_storm_records.py

Storm's records: the founder's intents and the ledger (record design v2 §2, §5 rules 1, 2,
3, 7 and 8, §6 invariants 2, 8 and 9; w2-w3-design §1 and §2). Runnable as a script via `if
__name__ == '__main__'`. Classes: `_Store`, `LedgerTests`, `WriteTests`, `ValidationTests`,
`ResolutionTests`. Functions: `stop`, `meta`, `row`, `keyed`. Contains tests.

[`tests/test_storm_records.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_records.py) · code · 19981 bytes

### test_storm_redact.py

Redaction of what storm stores (design ch 16 §3; §0.76) and the raw per-turn CLI logs (ch 08
§4; §0.106). Runnable as a script via `if __name__ == '__main__'`. Classes: `SecretsCase`,
`RedactTests`, `StoredRecordTests`, `LogTests`, `RawTurnLogTests`, `EngineTests`,
`WakeScrubTests`, `TypedTextTests`, and 3 more. Functions: `leaky`, `consume`. Contains
tests.

[`tests/test_storm_redact.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_redact.py) · code · 53387 bytes

### test_storm_replacement.py

Coordinator replacement on full context (w5-w7-design W7; the plan's decision 4 and C).
Runnable as a script via `if __name__ == '__main__'`. Classes: `RuleTests`, `DeclaredTests`,
`_Coordinators`, `FactsTests`, `RecentMessagesTests`, `HandoffNoteTests`, `RulesTests`,
`PilotTests`, and 1 more. Functions: `features`, `sized`, `user_inputs`. Contains tests.

[`tests/test_storm_replacement.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_replacement.py) · code · 27140 bytes

### test_storm_retention.py

The daily retention prune (design ch 08 §6, §0.106; storm B4 PR 22). Runnable as a script
via `if __name__ == '__main__'`. Classes: `_Store`, `EventsTests`, `RowsTests`,
`KeptAlwaysTests`, `BatchesAndFailuresTests`, `ResumeTests`, `DailyTaskTests`. Functions:
`ago`. Contains tests.

[`tests/test_storm_retention.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_retention.py) · code · 21919 bytes

### test_storm_review.py

The review queue end to end on the fake claude CLI through the engine and the decision route
(design ch 15 §5–§7; ch 18 §2's proof for PR 9): a held call's item opens in one transaction
and the route's decision goes into the call; `decided_by` is the server's; a decision is
single-use and bound to its input's hash; a call that is gone gets a grant the retry spends
once; scope limits by tier; "make it a rule" needs the server's sentence; revoking a default

[`tests/test_storm_review.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_review.py) · code · 25279 bytes

### test_storm_review_queue.py

The review queue's own rules (design ch 15 §3, §5, §9; ch 07 §5.1; ch 17 §2.5): expiry, the
queue's order and paging, the person's rules and XO's default rules over the routes, paid
usage, the loop breaker's counts, and the routes' refusals (503, 404, 422, the browser write
guard). Runnable as a script via `if __name__ == '__main__'`.

[`tests/test_storm_review_queue.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_review_queue.py) · code · 34550 bytes

### test_storm_review_withdraw.py

Decision-card data: titles, reasons, grouped risks, reasoned recommendations, and a `why`
per withdrawal. Runnable as a script via `if __name__ == '__main__'`. Classes:
`CardShapeTests`, `WithdrawTests`. Functions: `_request`. Contains tests.

[`tests/test_storm_review_withdraw.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_review_withdraw.py) · code · 14478 bytes

### test_storm_routing_setup.py

Routing chooses every new thread's model and effort (design ch 11 §3.3, ch 10 §3.3, ch 12
§4; owner §0.103, §0.105; B4 PR 21). Classes: `SetupTestCase`, `CoordinatorChoosesTests`,
`CatalogToolTests`, `PersonsPinTests`, `DecisionModelChoosesTests`,
`SlowCatalogRoutingTests`, `SetupDecisionTests`. Functions: `_pc_starting`, `_choice`,
`_catalog`. Contains tests.

[`tests/test_storm_routing_setup.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_routing_setup.py) · code · 48881 bytes

### test_storm_runs.py

Storm's sub-agent runs on the fake claude CLI (design ch 14; ch 18 §2's proof for PR 14):
the run tree from fake events at depth 2 with its ancestry, progress coalesced to one
aggregate a second, a sub-agent's held call moving its run to `waiting` and back, one run
stopped and confirmed only by its end event, a runtime without `runs.stop`, boot after a
crash (lost runs, the resume note), reconcile with the CLI's files, and transcript paging

[`tests/test_storm_runs.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_runs.py) · code · 43171 bytes

### test_storm_runs_routes.py

Storm's run routes (ch 17 §2.3): every route's shape and errors, on the fake claude CLI,
driven in the engine's own event loop. Runnable as a script via `if __name__ == '__main__'`.
Classes: `NoRunControl`, `RunRouteTests`. Functions: `app`. Built with FastAPI. Contains
tests.

[`tests/test_storm_runs_routes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_runs_routes.py) · code · 12959 bytes

### test_storm_runtime_conformance.py

What every storm runtime must offer, checked the same way for each (mixed-runtime plan, step
4). Runnable as a script via `if __name__ == '__main__'`. Classes: `ConformanceTests`.
Contains tests.

[`tests/test_storm_runtime_conformance.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_runtime_conformance.py) · code · 4721 bytes

### test_storm_runtime_policy.py

The runtime policy and the choice of a new thread's runtime (`storm/runtime_policy.py`,
mixed-runtime plan step 5). Runnable as a script via `if __name__ == '__main__'`. Classes:
`ChooseTests`, `PolicyTests`, `ListingTests`, `StoredPolicyTests`. Functions: `ok`,
`limited`, `logged_out`. Contains tests.

[`tests/test_storm_runtime_policy.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_runtime_policy.py) · code · 8911 bytes

### test_storm_stone_glass.py

What xo-coworker's stone-and-glass UI needs from storm: shared files with plain-word titles,
tool words that match what the UI shows, the person's shape kept across devices, and `busy`
whenever an agent is running. Classes: `WordsTests`, `SharedTitleTests`, `ShapeTests`,
`BusyTests`. Contains tests.

[`tests/test_storm_stone_glass.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_stone_glass.py) · code · 8378 bytes

### test_storm_store.py

Storm's store, the engine lock and boot recovery (design ch 08; ch 07 §9). Runnable as a
script via `if __name__ == '__main__'`. Classes: `_Temp`, `SchemaTests`, `TransactionTests`,
`HandBackTests`, `WriteAheadLogTests`, `LockTests`, `RecoveryTests`. Functions:
`load_sample`, `columns_of`, `schema_of`, `digest`. Contains tests.

[`tests/test_storm_store.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_store.py) · code · 50328 bytes

### test_storm_store_migrations.py

The store's checks on open and on migration (W11, the gaps left in 454478a). Runnable as a
script via `if __name__ == '__main__'`. Classes: `CheckConstraintTests`,
`CurrentVersionTests`, `MigrationCheckTests`, `SchemaThreeTests`, `SchemaTenTests`,
`SchemaElevenTests`, `SchemaTwelveTests`, `SchemaThirteenTests`, and 1 more. Functions:
`memory`, `migrated_v1`, `changed`, `row_counts`. Contains tests.

[`tests/test_storm_store_migrations.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_store_migrations.py) · code · 37374 bytes

### test_storm_stream.py

Storm's stream on real turns (ch 09; ch 18 §2 PR 8: "snapshots rebuild the same blocks as
the live stream"): real turns on the fake claude through the engine, and three views of each
compared Classes: `StreamCase`, `LiveHistoryReconnectTests`, `ResumeTests`,
`ShutdownSignalTests`, `ExactlyOnceTests`, `HiddenWithADeletedThreadTests`. Functions:
`rich_turn`. Contains tests.

[`tests/test_storm_stream.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_stream.py) · code · 23638 bytes

### test_storm_stream_bus.py

The bus (ch 09 §3, §4) on its own: coalescing on an injectable clock, file sizes at most
four a second, a slow subscriber (live frames dropped first, then `reset`; the queue never
grows past its bound), heartbeats, and filters. Classes: `StubSource`, `Feed`, `BusCase`,
`CoalescingTests`, `BackPressureTests`, `EngineViewTests`, `HeartbeatTests`, `FilterTests`,
and 1 more. Functions: `_until_closed`. Contains tests.

[`tests/test_storm_stream_bus.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_stream_bus.py) · code · 13247 bytes

### test_storm_stream_presenter.py

The turn presenter and its wording table (ch 09 §2, §2.1), as a pure fold: the same stored
events always give the same blocks, whatever came live in between. Runnable as a script via
`if __name__ == '__main__'`. Classes: `Turn`, `WordingTests`, `FoldTests`, `DegradeTests`,
`MoreWordingTests`, `StoredStepsTests`, `TurnsTests`. Functions: `fold`. Contains tests.

[`tests/test_storm_stream_presenter.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_stream_presenter.py) · code · 21312 bytes

### test_storm_stream_routes.py

Storm's stream routes (ch 17 §2.4): GET /api/chat/stream, /api/chat/sessions/{id}/stream and
/api/chat/events. Runnable as a script via `if __name__ == '__main__'`. Classes:
`SseResponse`, `StreamRouteTests`. Functions: `app`. Built with FastAPI. Contains tests.

[`tests/test_storm_stream_routes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_stream_routes.py) · code · 14798 bytes

### test_storm_summaries.py

A thread's one-sentence summary (v2): written when its turn ends from the thread's own
record, kept to 90 characters, rewritten only when there is something new, and asked of an
agent whose oneshot is isolated. Runnable as a script via `if __name__ == '__main__'`.
Classes: `CleanTests`, `SummaryTests`, `BackgroundModelTest`. Contains tests.

[`tests/test_storm_summaries.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_summaries.py) · code · 13327 bytes

### test_storm_tags.py

Projects tagged in a Workspace message: XO sends it to each of them, and the Workspace
coordinator replies in the Workspace chat. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `TagTests`, `ProjectNameTests`, `TaggedMessageTests`. Contains tests.

[`tests/test_storm_tags.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_tags.py) · code · 12014 bytes

### test_storm_tasks.py

"""W5: goals, tasks and results, the tools that write them, and the wakes that go away
(record design v2 §2 to §6; w5-w7-design W5). Contains tests.

[`tests/test_storm_tasks.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_tasks.py) · code · 75954 bytes

### test_storm_thread_delete.py

Deleting a thread through the routes on a real git project: loss refusal, hiding, undo,
expiry and purge. Runnable as a script via `if __name__ == '__main__'`. Classes: `Case`,
`CanDeleteTests`, `DeleteTests`, `WouldLoseWorkTests`, `RunningTests`, `RestoreTests`,
`PurgeTests`. Functions: `app`, `running_turn`. Built with FastAPI. Contains tests.

[`tests/test_storm_thread_delete.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_thread_delete.py) · code · 35551 bytes

### test_storm_thread_git.py

A thread branch's git state (`worktrees/state.py`) on real temp repositories, its pull
request through a fake `gh`, and the tracker in the engine's life: the listing shows it, a
removed thread keeps it, and each change is one `thread.git` event. Runnable as a script via
`if __name__ == '__main__'`. Classes: `ReadTests`, `PullRequestTests`, `TrackedRouteTests`.
Functions: `commit`, `gh_result`. Contains tests.

[`tests/test_storm_thread_git.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_thread_git.py) · code · 22696 bytes

### test_storm_thread_status.py

A thread's state follows the store's records, not an agent's last word; the API keeps the
words the Space's UI knows. Classes: `ThreadStatusTests`, `ReopenFrameTests`. Contains
tests.

[`tests/test_storm_thread_status.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_thread_status.py) · code · 16452 bytes

### test_storm_timers.py

W6a: one timer system, and leases (record design v2 §4, §5 rules 5, 6, 7 and 9, §6
invariants 4, 6, 7 and 9; w5-w7-design W6). Classes: `_Timers`, `AtTests`, `EveryTests`,
`RestartTests`, `EventTests`, `LeaseTests`, `OrphanTests`, `FlowTests`. Functions:
`_reaped`. Contains tests.

[`tests/test_storm_timers.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_timers.py) · code · 26598 bytes

### test_storm_tries.py

Try once: `POST /api/chat/try` opens a read-only thread on the `try preset, marked
extra.try`, for a saved agent, an unsaved form or an open card, and a finished try's
worktree is removed once its session is cold. Classes: `TriesTestCase`, `TryTests`,
`TidyTests`. Contains tests.

[`tests/test_storm_tries.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_tries.py) · code · 10879 bytes

### test_storm_turn_end.py

A turn ends at `no_reply_needed` (storm plan W5). Classes: `TurnEndTests`,
`SteeredInputTests`. Functions: `called`, `first_output`, `replay`. Contains tests.

[`tests/test_storm_turn_end.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_turn_end.py) · code · 13487 bytes

### test_storm_waiting.py

A session a gate holds back (a usage limit, the paid gate, near a limit, the founder) is
`queued` with no process: it isn't busy, and its view, its `session` event and its thread
say what it waits for and until when. Runnable as a script via `if __name__ == '__main__'`.
Classes: `WaitValueTests`, `EngineWaitTests`, `ThreadWaitTests`. Contains tests.

[`tests/test_storm_waiting.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_waiting.py) · code · 16165 bytes

### test_storm_workspace_eval.py

The workspace router on 20 labelled owner messages, before and after 12-21 ("the workspace
coordinator answers; only work goes to a project"). Runnable as a script via `if __name__ ==
'__main__'`. Classes: `WorkspaceEvalTests`. Functions: `_load`, `_named`, `_before`,
`_after`. Contains tests.

[`tests/test_storm_workspace_eval.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_workspace_eval.py) · code · 3897 bytes

### test_storm_worktree_guards.py

The guards today's code gains for thread worktrees (design ch 13 §7): a backup never carries
a checkout (W3), `ensure_xo_structure` and the doctor never look inside `.xo/worktrees/`,
and project removal takes XO's worktrees along and refuses for any other. Runnable as a
script via `if __name__ == '__main__'`. Classes: `Case`, `BackupTests`, `StructureTests`,
`DoctorTests`, `ProjectRemovalTests`. Contains tests.

[`tests/test_storm_worktree_guards.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_worktree_guards.py) · code · 9529 bytes

### test_storm_worktrees.py

A thread's worktree on disk (design ch 13 §1–§6), on real temp git repositories: where it
goes, creating and reusing it, the refusals, a rename of the project folder, bringing it
back after a removal, what removal would lose, the removal itself, and the project's other
worktrees. Runnable as a script via `if __name__ == '__main__'`.

[`tests/test_storm_worktrees.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_worktrees.py) · code · 22559 bytes

### test_storm_worktrees_engine.py

Storm's worktrees in the engine's life (design ch 13 §2, §4–§6) on the fake claude CLI and a
real temp git project: the preparer makes and records a thread's tree before its process
starts (and its failure paths), a tree removed while the thread was resolved comes back at
the same path, a worktree a CLI made is reported once, the 7-day sweep, and the routes.
Runnable as a script via `if __name__ == '__main__'`.

[`tests/test_storm_worktrees_engine.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_storm_worktrees_engine.py) · code · 35096 bytes

### test_swarm_api.py

Python module `test_swarm_api.py`. Classes: `ClientPatch`, `TransportTests`,
`FeatureModuleTests`, `OneDoorTests`. Functions: `run`, `fake_response`. Contains tests.

[`tests/test_swarm_api.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_swarm_api.py) · code · 8729 bytes

### test_telemetry_project_queries.py

Project reads use session indexes without changing projected answers. Classes:
`ProjectQueriesTests`. Contains tests.

[`tests/test_telemetry_project_queries.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_telemetry_project_queries.py) · code · 7867 bytes

### test_telemetry_sources.py

Telemetry source configuration: descriptors, saving paths and the per-source collection
switch the Agents tab's Configure page drives. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `FakeStore`, `DescribeSourceTests`, `SaveSourceTests`,
`BuilderSwitchTests`, `SourcesTests`, `RouterTests`. Functions: `_payload`, `_source`. Built
with FastAPI. Contains tests.

[`tests/test_telemetry_sources.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_telemetry_sources.py) · code · 9568 bytes

### test_telemetry_totals.py

Stored projections commit atomically with facts and survive upgrades. Classes:
`TotalsTests`. Contains tests.

[`tests/test_telemetry_totals.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_telemetry_totals.py) · code · 16348 bytes

### test_terminal_api.py

routers/cowork_agent/terminal.py over HTTP and WebSocket. Runnable as a script via `if
__name__ == '__main__'`. Classes: `_Server`, `TerminalApiTests`, `WebsocketGuardTests`.
Functions: `_app`, `_read_until`. Built with FastAPI. Contains tests.

[`tests/test_terminal_api.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_terminal_api.py) · code · 20412 bytes

### test_terminal_service.py

services/terminal: scrollback, environment, starting folder, registry rules. Runnable as a
script via `if __name__ == '__main__'`. Classes: `ScrollbackTests`, `EnvironmentTests`,
`StartFolderTests`, `NameTests`, `RegistryTests`. Contains tests.

[`tests/test_terminal_service.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_terminal_service.py) · code · 15955 bytes

### test_theme.py

Theme preferences persist independently of branding and the checkout. Runnable as a script
via `if __name__ == '__main__'`. Classes: `ThemeTests`. Built with FastAPI. Contains tests.

[`tests/test_theme.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_theme.py) · code · 8347 bytes

### test_timeline_routes.py

Timeline lines carry `pid`, and the timeline routes must serve them. Runnable as a script
via `if __name__ == '__main__'`. Classes: `TimelineRouteTests`. Built with FastAPI. Contains
tests.

[`tests/test_timeline_routes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_timeline_routes.py) · code · 3409 bytes

### test_todo_status.py

Inbox project activity retains the backend todo lifecycle vocabulary. Runnable as a script
via `if __name__ == '__main__'`. Classes: `TodoStatusTests`. Contains tests.

[`tests/test_todo_status.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_todo_status.py) · code · 1142 bytes

### test_todos_conflicts.py

A `todos.json` the store cannot read is refused, never overwritten. Runnable as a script via
`if __name__ == '__main__'`. Classes: `_Sandbox`, `StoreTests`, `RouteTests`. Built with
FastAPI. Contains tests.

[`tests/test_todos_conflicts.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_todos_conflicts.py) · code · 5255 bytes

### test_uninstall_sh.py

uninstall.sh — the functions that decide what gets removed. Runnable as a script via `if
__name__ == '__main__'`. Classes: `UninstallShTests`. Contains tests.

[`tests/test_uninstall_sh.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_uninstall_sh.py) · code · 3139 bytes

### test_upkeep.py

The silent upkeep of XO's own logs: what it changes, what it leaves, and a stop at every
step. Runnable as a script via `if __name__ == '__main__'`. Classes: `Base`, `RepairTests`,
`PackTests`, `OddFilesTests`, `SecondReviewTests`, `BoundedRunTests`, `LateWriteTests`,
`StoppedAnywhereTests`, and 3 more. Functions: `old_codex`, `claude_line`. Contains tests.

[`tests/test_upkeep.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_upkeep.py) · code · 30138 bytes

### test_usage_all_runtimes.py

`/api/usage` (the dashboard) and the daily usage sync cover every runtime, not only the
Space's agent. Runnable as a script via `if __name__ == '__main__'`. Classes:
`MergedViewTests`, `RouteTests`, `_SyncRuntime`, `SyncTests`. Functions: `setUpModule`.
Built with FastAPI. Contains tests.

[`tests/test_usage_all_runtimes.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_usage_all_runtimes.py) · code · 17564 bytes

### test_usage_reporting_status.py

Python module `test_usage_reporting_status.py`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `UsageReportingStatusTests`. Contains tests.

[`tests/test_usage_reporting_status.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_usage_reporting_status.py) · code · 5968 bytes

### test_usage_service.py

The usage service (`services/telemetry`) over transcripts shaped as Claude Code and Codex
wrote them on 11-27: what counts once (streamed parts, copies in other files, forks, sub-
agents), which day it lands on, and that only changed files are read again. Runnable as a
script via `if __name__ == '__main__'`. Classes: `_ServiceTest`, `ClaudeTests`,
`CodexTests`, `ArgusImportTests`, `MergedTests`, `KeyedTests`.

[`tests/test_usage_service.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_usage_service.py) · code · 46682 bytes

### test_watcher_scheduler.py

The watcher as the scheduler's clock: one guarded call per tick. Runnable as a script via
`if __name__ == '__main__'`. Classes: `WatcherSchedulerTests`. Functions: `_at`, `_job`.
Contains tests.

[`tests/test_watcher_scheduler.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_watcher_scheduler.py) · code · 11086 bytes

### test_workspace_document.py

Space's data files are real files, materialised by the watcher. Runnable as a script via `if
__name__ == '__main__'`. HTTP routes: `GET /{name}.json`, `GET /data/{name}.json`, `GET
/data/session_prompts.json`. Classes: `WorkspaceViewFileTests`,
`AbandonedWorkspaceStateTests`, `XoDataRouteTests`. Functions: `_env`, `_workspace`.
Contains tests.

[`tests/test_workspace_document.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_workspace_document.py) · code · 17986 bytes

### test_xo_root_identity.py

One XO root, one project identity. Runnable as a script via `if __name__ == '__main__'`.
Classes: `ProjectIdentityTests`, `MixedCaseFolderTests`, `StorageRootBootTests`. Functions:
`_project`. Contains tests.

[`tests/test_xo_root_identity.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_xo_root_identity.py) · code · 12027 bytes

### test_xo_structure.py

Every xo-project carries the same `.xo/`. Runnable as a script via `if __name__ ==
'__main__'`. Classes: `CanonicalSampleTests`, `_Sandbox`, `CreationPathTests`,
`SafetyTests`, `StoreCompatibilityTests`, `WatcherCheckTests`, `GitTests`. Functions:
`_files`, `_fixture`. Contains tests.

[`tests/test_xo_structure.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/test_xo_structure.py) · code · 17231 bytes

### uninstall_sh_harness.sh

tests/uninstall_sh_harness.sh — exercises uninstall.sh's resolve_repo_dir, resolve_roots,
remove_path guards and remove_checkout in isolation, plus one full --yes run against a
fabricated managed install. Shebang `#!/usr/bin/env bash`. Functions: `ok`, `bad`, `check`,
`make_install`.

[`tests/uninstall_sh_harness.sh`](https://github.com/quirq-ai/xo-space/blob/main/tests/uninstall_sh_harness.sh) · code · 9689 bytes

### usage_clock.py

Pin the usage dashboard's "today" for a test. Functions: `frozen_today`. Contains tests.

[`tests/usage_clock.py`](https://github.com/quirq-ai/xo-space/blob/main/tests/usage_clock.py) · code · 1061 bytes

_Generated 2026-12-24 12:54 UTC from `main`._
