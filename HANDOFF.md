# Handoff: g0-evo-check (TPL-6, P2528#23oct-1258f)

Done (commit "feat: API evolution check"): api_snapshots/ with 0.1.0, tests/evolution.rs (strict), just api-check / api-save, CI step, .githooks/pre-commit, rename.py re-saves the snapshot, README "Changing the API", FEATURES TPL-6, CHANGELOG, AGENTS. Branch rebased onto s/23oct2026-tpl-setup (just setup sets core.hooksPath).

Verified by hand: led_off renamed, version unchanged -> git commit refused by the hook; led_toggle added at the end + bump -> hook passes; added mid-trait -> breaking (ids shift), correct.

Next: wire_weaver_evolution is not on wire_weaver master yet. Uncommitted here: .cargo/config.toml (patch to ~/git/.wt/ww-evo-check/wire_weaver) and Cargo.lock. Once on master: delete .cargo/config.toml, cargo update -p wire_weaver_evolution (pins all wire_weaver crates to the new commit; check firmware/Cargo.lock follows the same commit), commit the lock, just test --changed, just lint, git rm HANDOFF.md, tpm work ready.

Gotcha: api-check has no --locked: a version bump changes Cargo.lock and --locked would fail with a lock error instead of the report.
