# Handoff: g0-led-sync (P2528#23oct-1259, FW-10 FW-11 API-4)

## Done (uncommitted-free, on s/24oct2026-g0-led-sync, rebased onto main cc1c30b v0.1.5)

- API 0.3.0 (`nucleo_g0b1re_api`): `leds: ww_indication::Indication`, `clock: ww_timebase::Clock`, both `#[since = "0.3.0"]`; led_on/led_off docs say solid on / off. `just api-check` passes (only the 0.1.0 snapshot exists: v0.1.5 released 0.2.0 without `just api-save`; told nobody yet, tell parent).
- Firmware builds (dev): `src/led.rs` (bedrock_led `Indication<1>`, TIM2_CH1 PWM on PA5 at 1 kHz, `run_with` aligned to `crate::sync::SYNC`), `src/sync.rs` (bedrock_sync `Sync` static), `src/ww/leds.rs`, `src/ww/clock.rs` (copied from Donguru's, ClockServer, U32 µs, NO_LINE), `LEDS_NAMES` in the consts impl of `src/ww/device.rs`; time driver `time-driver-tim4` (embassy's "any" picks TIM15 on the G0B1 today, named to keep TIM2 free). `led_at_boot` true = solid On, false = breath (`led::DEFAULT_MODE` = `look::OK.mode`, 3 s breath). handler_model adds `clock.steer=async`.
- Lock files: cargo moved embedded_bedrock to e92fe25 and wire_weaver to 10145c4 (both pushed main); bedrock_led/bedrock_sync come from embedded_bedrock git.
- Client `nucleo_g0b1re_client/src/sync.rs`: leds_mode/set_leds_mode, brightness/set_brightness, identify(Duration), clock_steering() (the connection's own auto steering, wire_weaver_client CLT-46, on by default), wait_clock_locked(timeout), clock_check() (shared_now vs PC UTC at mid round trip, ± rtt/2), clock_line().
- CLI: `g0b1re leds show|mode|brightness|identify`, `g0b1re clock [--watch N] [--timeout S]`. Builds; not run.

## Done since (24 Oct, second conversation)

- 60d6f05 fix(api): snapshot of the released 0.2.0 (parent's ask; on top, not rebased: parent denied the rewrite). g0-pindiag has the same file (12bc08e), byte-identical.
- Python: leds_mode/brightness properties, identify(), wait_clock_locked(), clock_check() dict; examples/clock.py.
- Board run: flashed, `g0b1re clock` locks; leds commands work; TIM2 CCR1 ramps (breath). Lock never came with bedrock_sync's default 2 ms: host's error bound over RTT is ~4.2 ms (min_rtt/2 + 2 rms) -> firmware/src/sync.rs CONFIG lock_within_us 10 ms.
- FEATURES FW-10 FW-11 API-4 HOST-6 PY-3; CHANGELOG [Unreleased].

## Next

1. README "LED and clock" section with the 300 s numbers ($CLAUDE_JOB_DIR/tmp/clock300.txt).
2. Squash wip commits into conventional commits; git rm HANDOFF.md; just test --changed, just lint; tpm work ready.

## Gotchas

- The API macro reads the workspace Cargo.lock: after adding a dep run `cargo fetch` at the root first.
- ww_si `i32` is not enabled in firmware: no `NumericValue::I32`.
- Two Nucleos for the in-phase demo are not available: one board with residual numbers is the accepted proof.
- PATH in this shell lacks ~/.cargo/bin and ~/.local/bin: export PATH=$HOME/.cargo/bin:$HOME/.local/bin:$PATH.
- `led off`/`led blink` leave LD4 solid off until a reset (no breath command in the API).
