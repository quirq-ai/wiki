<!-- quirq-wiki-generated repo=test-pipelines dir=src/qqresults -->

# test-pipelines / src/qqresults

Source: [src/qqresults](https://github.com/quirq-ai/test-pipelines/tree/main/src/qqresults) in [test-pipelines](https://github.com/quirq-ai/test-pipelines).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### __init__.py

qqresults: test results, verdicts and failure records for quirq infra (qq).

[`src/qqresults/__init__.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/__init__.py) · code · 105 bytes

### bundle.py

A run bundle: one run's records as files, written once. Classes: `BundleError`, `Bundle`.
Functions: `dirname`, `write`, `read`.

[`src/qqresults/bundle.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/bundle.py) · code · 2318 bytes

### cli.py

qqresults: test results, verdicts and failure records for quirq infra (qq). Runnable as a
script via `if __name__ == '__main__'`. Functions: `cmd_sink`, `cmd_show`, `cmd_import`,
`cmd_collect`, `cmd_query`, `cmd_scorecard`, `cmd_flakes`, `cmd_recurrence`, and 6 more.

[`src/qqresults/cli.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/cli.py) · code · 42592 bytes

### compat.py

The compatibility check: does every repo of the org work with qq, without being onboarded?
Runnable as a script via `if __name__ == '__main__'`. Classes: `CompatError`. Functions:
`job_name`, `plan_artifact`, `read_skip`, `plan`, `read_plan`, `kind_commands`,
`run_kind_commands`, `run_jobs`, and 8 more.

[`src/qqresults/compat.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/compat.py) · code · 26797 bytes

### errors.py

Python module `errors.py`. Classes: `Error`.

[`src/qqresults/errors.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/errors.py) · code · 124 bytes

### failures.py

Failure records (plan §5.10); V0-TST-04. Classes: `FailureError`, `State`, `Target`.
Functions: `security_text`, `reads_as_security`, `free_text_reads_as_security`, `now`,
`failure_id`, `dirname`, `looks_security_related`, `new`, and 21 more.

[`src/qqresults/failures.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/failures.py) · code · 42260 bytes

### flakes.py

Known flakes and new tests, from the store's history (V1-TST-02, V1-TST-03). Classes:
`FlakesError`, `Thresholds`, `TestStats`, `History`. Functions: `per_test`, `history`,
`history_path`, `read`, `exonerate_known`, `new_tests`, `refuse_flaky_new`.

[`src/qqresults/flakes.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/flakes.py) · code · 12435 bytes

### infra.py

infra-config's TOML files, read as data. Classes: `InfraConfigError`. Functions: `read`.

[`src/qqresults/infra.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/infra.py) · code · 1320 bytes

### junit.py

JUnit XML in, normalized Results out: the result sink (plan §5.2, like ResultSink for
ResultDB). Classes: `JUnitError`. Functions: `exception_class`, `informative_type`, `parse`,
`parse_file`.

[`src/qqresults/junit.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/junit.py) · code · 14455 bytes

### model.py

The records of the results store (plan §5.4, §5.10). Classes: `Status`, `RunKind`,
`VerdictStatus`, `_Record`, `Change`, `Run`, `Result`, `CaseVerdict`, and 3 more. Functions:
`is_time`, `canonical_json`, `digest`.

[`src/qqresults/model.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/model.py) · code · 13079 bytes

### policy.py

Verdict policy, from infra-config's flakes.toml [verdict] (read as data, infra.py). Classes:
`PolicyError`, `Policy`. Functions: `from_infra_config`.

[`src/qqresults/policy.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/policy.py) · code · 3994 bytes

### quarantine.py

Quarantine with expiry (V1-TST-01, flakes.toml [quarantine]). Classes: `QuarantineError`,
`Entry`, `Quarantine`. Functions: `parse`, `load`, `apply`, `only_landed`, `add`.

[`src/qqresults/quarantine.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/quarantine.py) · code · 9836 bytes

### recurrence.py

Failure classes and recurrence (V1-TST-04, plan §5.10; infra-config postmortem.toml).
Classes: `RecurrenceError`, `Rule`, `Recurring`. Functions: `rule_from_infra_config`,
`failure_class`, `marker`, `find`, `issue_title`, `issue_body`, `file_items`.

[`src/qqresults/recurrence.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/recurrence.py) · code · 8478 bytes

### retry.py

Retry, then compare with base (plan §3 P5, flakes.toml [verdict]); V0-TST-03. Classes:
`RetryError`, `RestoreError`, `Rechecked`. Functions: `shell`, `run_setup`, `git`,
`run_tests`, `child_run`, `decide`, `recheck`, `queue_base_derivable`, and 2 more.

[`src/qqresults/retry.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/retry.py) · code · 25465 bytes

### scorecard.py

Scorecard v0: plan §8's metrics, computed from the results store, never typed by hand.
Classes: `Metric`, `Scorecard`. Functions: `red`, `parse_time`, `fmt_time`, `job_key`,
`workflow_key`, `gate_time`, `push_before`, `push_order`, and 14 more.

[`src/qqresults/scorecard.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/scorecard.py) · code · 31471 bytes

### sink.py

The result sink: JUnit reports from one job become one run bundle. Classes: `SinkError`.
Functions: `find_reports`, `sink`.

[`src/qqresults/sink.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/sink.py) · code · 8486 bytes

### store.py

The results store v0: write-once run bundles in a directory tree, with simple queries.
Classes: `StoreError`, `RunFilter`, `FileStore`. Functions: `open_store`, `is_derived`,
`not_appended`, `read_accepted`, `check_append_only`.

[`src/qqresults/store.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/store.py) · code · 12847 bytes

### verdict.py

Verdicts, computed mechanically from Results (plan §5.4). Functions: `by_test`,
`test_status`, `compute`.

[`src/qqresults/verdict.py`](https://github.com/quirq-ai/test-pipelines/blob/main/src/qqresults/verdict.py) · code · 1957 bytes

_Generated 2026-12-29 14:06 UTC from `main`._
