# Handoff: g0-pindiag (FW-12, TPL-11), 24 Oct 2026

## Done (2 commits on s/24oct2026-g0-pindiag, on dbae06f)

- API: `ww_impl!(pins: ww_pin_diag::PinDiag)` at the root, version 0.1.0 -> 0.2.0 (api-check passed on dbae06f).
- Firmware `firmware/src/pins.rs`: `with_points!` is the one list (50 free pins of docs/board/nucleo_g0b1re-pins.md + PC13 READ_ONLY); `Pins` over `Flex`, analog until set/read, `release_all` back to analog; `ww.rs` serves `pins_*`, `POINTS=fn`, releases on `LinkEvent::Down` (disconnect or peer timeout). `main.rs`: `pins::Pins::new(pins::take!(p))`.
- Host test `nucleo_g0b1re_client/tests/board_pins.rs`: the firmware list (read as text) equals the pin table's free rows; READ_ONLY only on shared pins.
- `just pins` (`ww --rtt chip --probe {{probe}} pins tui --board docs/board/nucleo_g0b1re.toml`), `probe` var defined as in the device suite; `docs/board/nucleo_g0b1re-pins-test.toml` (all free pins floating); README "Pins" with the jumper test (CN7 1-2, PC10-PC11); FEATURES FW-12, TPL-11; CHANGELOG under [Unreleased].
- Lock files: firmware and host both on wire_weaver 10145c4 (has ww-rtt, on GitHub).
- Board run (omarchy-m1, ST-LINK 066AFF515754888367185041, release firmware): `ww pins list` 51 points; `ww pins test` all 50 free pins floating, GND/supply ok, no shorts; `--plan` passes, exit 0; `just pins` TUI draws CN7/CN10/Arduino headers, drive works, quit releases; kill -9 of the TUI: GPIOC MODER 0xf0100000 right after, 0xffffffff 12 s later (released by peer timeout). Board released to g0-led-sync.
- `just test` passed (before the rebase).

## Next

1. `tpm work rebase` onto main cc1c30b (v0.1.5, device suite landed: API 0.2.0 with `device.*`, justfile `probe` var, runner `--probe 0483:374b`). Conflicts expected in nucleo_g0b1re_api (version, lib.rs), firmware ww.rs/main.rs/Cargo.toml, justfile (keep main's `probe` definition, drop mine), README, Cargo.lock (regenerate). The API then needs the next bump over main's (`just api-check` names it, likely 0.3.0); fix FEATURES/CHANGELOG wording "API (0.2.0)" accordingly. `pins` stays at the root of the API, next to `device`.
2. `cd firmware && cargo build`, `just test`, `just lint` (not run yet). If the API moved, reflash and re-run `ww pins test --plan docs/board/nucleo_g0b1re-pins-test.toml` (ask g0-led-sync for the board first with `tpm work say`, only `--probe 0483:374b:066AFF515754888367185041`, never the J-Link).
3. `git rm HANDOFF.md`, squash it out, `tpm work ready --note ...`.

## Gotchas

- `ww pins tui` is only on wire_weaver branch s/23oct2026-ww-pins-tui (ab32916c, ready, not landed); a release build of its `ww` is in $CLAUDE_JOB_DIR/tmp/ww (put that dir first on PATH for `just pins`). The installed ~/.local/bin/ww (059c3f89) has no `pins tui`. When TOOL-21 lands and is pushed, nothing in this repo pins it (ww is a tool, `just setup` installs it).
- `ww pins test --plan F --watch PC13` tests only the watched point (the plan's points are dropped): a ww quirk worth telling the parent / wire_weaver TOOL-21 session; the README avoids `--watch` with `--plan`.
- `tpm work claim API --repo nucleo_g0b1re_template` answered API-60 (another numbering), so no API row was added; FW-12 covers the API item.
- Floating free pins read random levels in the TUI: expected (input without pull).
