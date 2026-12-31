<!-- quirq-wiki-generated repo=sync dir=tests -->

# sync / tests

Source: [tests](https://github.com/quirq-ai/sync/tree/main/tests) in [sync](https://github.com/quirq-ai/sync).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### conftest.py

Python module `conftest.py`. Functions: `licence_policy`. Contains tests.

[`tests/conftest.py`](https://github.com/quirq-ai/sync/blob/main/tests/conftest.py) · code · 505 bytes

### test_cli.py

Python module `test_cli.py`. Functions: `test_version`. Contains tests.

[`tests/test_cli.py`](https://github.com/quirq-ai/sync/blob/main/tests/test_cli.py) · code · 250 bytes

### test_codeowners.py

Python module `test_codeowners.py`. Functions:
`test_codeowners_names_suraj_for_exactly_the_trust_paths`. Contains tests.

[`tests/test_codeowners.py`](https://github.com/quirq-ai/sync/blob/main/tests/test_codeowners.py) · code · 789 bytes

### test_guard.py

Python module `test_guard.py`. Functions: `make_repo`, `test_clean_repo_passes`,
`test_planted_parser_is_found`, `test_path_constant_in_another_module`,
`test_marker_needs_a_reason`, `test_long_lines_stay_fast`,
`test_case_folding_that_changes_length`, `test_many_lines_stay_fast`, and 9 more. Contains
tests.

[`tests/test_guard.py`](https://github.com/quirq-ai/sync/blob/main/tests/test_guard.py) · code · 14335 bytes

### test_init.py

Python module `test_init.py`. Functions: `test_init_then_validate_passes`,
`test_same_inputs_same_bytes`, `test_kind_without_toolchain_pins_none`,
`test_two_kinds_one_toolchain_pin_it_once`, `test_refuses_existing_manifest`,
`test_refuses_dangling_manifest_link`, `test_refuses_linked_infra`,
`test_refuses_infra_file`, and 29 more. Contains tests.

[`tests/test_init.py`](https://github.com/quirq-ai/sync/blob/main/tests/test_init.py) · code · 14420 bytes

### test_manifest.py

Python module `test_manifest.py`. Functions: `changed_lines`,
`test_round_trip_fixture_is_byte_identical`, `test_round_trip_awkward_is_byte_identical`,
`test_set_pin_changes_only_the_digest_line`, `test_set_pin_version_and_source`,
`test_add_new_dep_pin`, `test_new_pin_needs_source`, `test_platform_pins`, and 13 more.
Contains tests.

[`tests/test_manifest.py`](https://github.com/quirq-ai/sync/blob/main/tests/test_manifest.py) · code · 8604 bytes

### test_mirror.py

Python module `test_mirror.py`. Functions: `test_licence_allowed`, `vendor`, `pkg`,
`test_check_keeps_allowed_and_lists_the_rest`,
`test_check_refuses_paths_outside_the_vendor_folder`,
`test_check_refuses_another_schema_and_an_empty_folder`, `test_pack_is_reproducible`,
`test_pack_refuses_symlinks`, and 17 more. Contains tests.

[`tests/test_mirror.py`](https://github.com/quirq-ai/sync/blob/main/tests/test_mirror.py) · code · 19554 bytes

### test_pins.py

Python module `test_pins.py`. Classes: `Registry`. Functions: `sha`, `artifact`,
`manifest_for`, `test_fetch_matching_pin`, `test_fetch_mismatch_fails_and_leaves_nothing`,
`test_fetch_mismatch_keeps_an_existing_file`,
`test_fetch_refuses_other_schemes_and_commit_pins`, `test_fetch_missing_source`, and 27
more. Contains tests.

[`tests/test_pins.py`](https://github.com/quirq-ai/sync/blob/main/tests/test_pins.py) · code · 17447 bytes

### test_schema.py

Python module `test_schema.py`. Functions: `manifest`, `problems`,
`test_product_manifests_validate`, `test_product_fixtures_present`, `test_minimal_manifest`,
`test_rejected`, `test_digest_forms`, `test_unknown_kind_only_with_kind_list`, and 10 more.
Contains tests.

[`tests/test_schema.py`](https://github.com/quirq-ai/sync/blob/main/tests/test_schema.py) · code · 7938 bytes

_Generated 2026-12-31 13:35 UTC from `main`._
