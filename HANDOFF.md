# Handoff: g0-pindiag (FW-12, TPL-11), 24 Oct 2026

## Done

- Rebased onto main cc1c30b (v0.1.5, device suite). `pins` sits at the API root next to `device`, `#[since = "0.3.0"]`, API 0.3.0; `pins_points` lives in the one `NucleoG0b1reApiConsts` impl in `firmware/src/ww/device.rs`; pins handlers are plain `fn`s (handler_model `_=sync`); `ServerState::new(led, last_reset, settings, pins)`; `LinkEvent::Down` detaches the log and releases the pins.
- `api_snapshots/nucleo_g0b1re_api_0_2_0.ron` saved from main cc1c30b as its own commit (g0-led-sync adds the same bytes).
- Lock files on wire_weaver 10145c4. `just test` and `just lint` pass after the rebase (this justfile has no `--changed`).
- Before the rebase: full board run (see git log of 124fb99/85fed2f era: `ww pins test` all 50 free pins floating, TUI works, release on kill).

## Next

1. Board (ask g0-led-sync with `tpm work say`, only `--probe 0483:374b:066AFF515754888367185041`): `just flash`, `ww --rtt STM32G0B1RETx --probe 0483:374b:066AFF515754888367185041 pins test --plan docs/board/nucleo_g0b1re-pins-test.toml`, `pins list`; release the board.
2. `git rm HANDOFF.md`, commit, `tpm work ready --note ...`.

## Gotchas

- g0-led-sync also bumps the API to 0.3.0 (leds, clock): whichever lands second takes the next bump.
- The parent denies history rewrites here: fix forward with new commits.
- `ww pins tui` only on wire_weaver s/23oct2026-ww-pins-tui; the earlier $CLAUDE_JOB_DIR build of it is gone (new job dir).
- `ww pins test --plan F --watch X` drops the plan's points (reported to the parent).
