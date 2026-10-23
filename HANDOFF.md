# Handoff: g0-evo-check (TPL-6, P2528#23oct-1258f)

Done: api_snapshots/ with 0.1.0, tests/evolution.rs (strict), just api-check / api-save, CI step, .githooks/pre-commit, scripts/hooks.py + just hooks (shim in .git/hooks chained after the existing hook, core.hooksPath never set), a "git hooks" step in setup.py, rename.py re-saves the snapshot, README, FEATURES TPL-6, CHANGELOG, AGENTS, checkout@v5. Lock files pinned to wire_weaver 059c3f8. Branch sits on s/23oct2026-tpl-setup (4977d7f): rebase after it lands (tpm work rebase).

Verified in a scratch clone: breaking rename refused at git commit (also from a worktree), old pre-commit runs first, --remove restores it; compatible addition at the end + bump passes.

Next: just test --changed, just lint, git rm HANDOFF.md, tpm work ready.

Gotchas: api-check has no --locked (a version bump changes Cargo.lock). Hooks were not installed in this repo's own .git/hooks (shared with the user's checkout): just setup / just hooks does it when the person runs it.
