<!-- quirq-wiki-generated repo=recipes dir=tests/fixtures -->

# recipes / tests/fixtures

Source: [tests/fixtures](https://github.com/quirq-ai/recipes/tree/main/tests/fixtures) in [recipes](https://github.com/quirq-ai/recipes).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### lan.repo.toml

TOML config `lan.repo.toml`. quirq-ai/lan as two go-module targets (V1 item 34: close the qq
build/test gap for Go). CI runs fetch, build and test on lan at a pinned commit with this
manifest until lan carries its own infra/repo.toml. Sections: `qq`, `toolchains.go`,
`[targets`.

[`tests/fixtures/lan.repo.toml`](https://github.com/quirq-ai/recipes/blob/main/tests/fixtures/lan.repo.toml) · code · 813 bytes

### wiki.repo.toml

TOML config `wiki.repo.toml`. quirq-ai/wiki as a static-docs repo (V1-REC-02 done-when: wiki
onboards with a manifest and no core code). CI builds, link-checks and deploys wiki at a
pinned commit with this manifest until wiki carries its own infra/repo.toml (V1-ONB-02).
Sections: `qq`, `toolchains.node`, `[targets`.

[`tests/fixtures/wiki.repo.toml`](https://github.com/quirq-ai/recipes/blob/main/tests/fixtures/wiki.repo.toml) · code · 884 bytes

### xo-space-image.repo.toml

TOML config `xo-space-image.repo.toml`. xo-space's container image through the container-
image adapter (V1-REC-01). presubmit builds it and deploys it on the runner (linux/amd64
only, to keep presubmit short; xo-space's own publish workflow builds linux/amd64 and
linux/arm64) at a pinned commit. It never runs package (a push). Sections: `qq`, `[targets`.

[`tests/fixtures/xo-space-image.repo.toml`](https://github.com/quirq-ai/recipes/blob/main/tests/fixtures/xo-space-image.repo.toml) · code · 565 bytes

_Generated 2027-01-02 12:44 UTC from `main`._
