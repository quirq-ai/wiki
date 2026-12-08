<!-- quirq-wiki-generated repo=xo-space dir=config/agents/antigravity -->

# xo-space / config/agents/antigravity

Source: [config/agents/antigravity](https://github.com/quirq-ai/xo-space/tree/main/config/agents/antigravity) in [xo-space](https://github.com/quirq-ai/xo-space).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### capabilities.json

JSON document `capabilities.json` whose top-level keys are `models`, `data`, `channels`,
`secrets`, `remote_control`. Structured data consumed by the surrounding app or tooling.

[`config/agents/antigravity/capabilities.json`](https://github.com/quirq-ai/xo-space/blob/main/config/agents/antigravity/capabilities.json) · code · 457 bytes

### manifest.json

JSON document `manifest.json` whose top-level keys are `name`, `boot_rank`, `binary`,
`install_url`, `account_kind`, `aliases`, `lifecycle`, `legacy_paths`, `home_dir`,
`env_file`, `config_file`, `agents_dir`, and 11 more. Structured data consumed by the
surrounding app or tooling.

[`config/agents/antigravity/manifest.json`](https://github.com/quirq-ai/xo-space/blob/main/config/agents/antigravity/manifest.json) · code · 1636 bytes

### model_pricing.json

JSON document `model_pricing.json` whose top-level keys are `version`, `rates_date`,
`units`, `sources`, `models`. Structured data consumed by the surrounding app or tooling.

[`config/agents/antigravity/model_pricing.json`](https://github.com/quirq-ai/xo-space/blob/main/config/agents/antigravity/model_pricing.json) · code · 5753 bytes

### settings.json

JSON document `settings.json` whose top-level keys are `cli_path_env`, `timeout`,
`transport`, `terminal_sandbox`. Structured data consumed by the surrounding app or tooling.

[`config/agents/antigravity/settings.json`](https://github.com/quirq-ai/xo-space/blob/main/config/agents/antigravity/settings.json) · code · 107 bytes

### setup.sh

config/agents/antigravity/setup.sh — install + configure the antigravity (agy) agent.
Shebang `#!/usr/bin/env bash`. Functions: `log`, `log_success`, `log_warn`, `log_error`,
`write_env_file`, `check_agy_cli`, `check_login`, `seed_onboarding_state`,
`install_xo_plugin`.

[`config/agents/antigravity/setup.sh`](https://github.com/quirq-ai/xo-space/blob/main/config/agents/antigravity/setup.sh) · code · 11353 bytes

_Generated 2026-12-08 17:18 UTC from `main`._
