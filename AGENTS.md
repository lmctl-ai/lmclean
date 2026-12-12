# AGENTS.md

lmclean is a native Rust host for scriptable file search and cleanup. Rules are lmcode programs compiled by lmscript to bytecode and run through `run_lmcode`; lmclean walks the filesystem and deletes what the rule selects. Dry-run is the default; `--exec` deletes, `--exec --trash DIR` moves matches and `--restore` reverts.

Start at [durable-memory/index.md](durable-memory/index.md) (purpose, decisions, build/run/test, std/REST/CLI interfaces, host flags).

## Relationships

```repo-map
repo: lmctl-ai/lmclean
depends_on: lmctl-ai/lmcode-rust   # Cargo.toml git dependency
```

## Quick commands

- `source ~/.cargo/env`, then `cargo build --release --locked`, `cargo test --locked`, `cargo clippy --all-targets`.
- `bash test.sh` runs the gate (unit tests, release build, examples, end-to-end dry-run/exec/trash/restore, exit codes).

## Rules for agents

- Preserve the safety contract: dry-run default, symlinks never followed, matched directories not re-filtered.
- Never run `--exec` on real data while testing; use scratch trees under `target/`.
- Update the matching `durable-memory/` chapter when behavior changes; keep `index.md` current.
- Do not commit secrets or transcripts. Do not edit `.github/workflows` for docs work.
