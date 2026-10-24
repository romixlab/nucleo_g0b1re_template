# Handoff: g0-led-sync (P2528#23oct-1259, FW-10 FW-11 API-4)

## Done (uncommitted-free, on s/24oct2026-g0-led-sync, rebased onto main cc1c30b v0.1.5)

- API 0.3.0 (`nucleo_g0b1re_api`): `leds: ww_indication::Indication`, `clock: ww_timebase::Clock`, both `#[since = "0.3.0"]`; led_on/led_off docs say solid on / off. `just api-check` passes (only the 0.1.0 snapshot exists: v0.1.5 released 0.2.0 without `just api-save`; told nobody yet, tell parent).
- Firmware builds (dev): `src/led.rs` (bedrock_led `Indication<1>`, TIM2_CH1 PWM on PA5 at 1 kHz, `run_with` aligned to `crate::sync::SYNC`), `src/sync.rs` (bedrock_sync `Sync` static), `src/ww/leds.rs`, `src/ww/clock.rs` (copied from Donguru's, ClockServer, U32 µs, NO_LINE), `LEDS_NAMES` in the consts impl of `src/ww/device.rs`; time driver `time-driver-tim4` (embassy's "any" picks TIM15 on the G0B1 today, named to keep TIM2 free). `led_at_boot` true = solid On, false = breath (`led::DEFAULT_MODE` = `look::OK.mode`, 3 s breath). handler_model adds `clock.steer=async`.
- Lock files: cargo moved embedded_bedrock to e92fe25 and wire_weaver to 10145c4 (both pushed main); bedrock_led/bedrock_sync come from embedded_bedrock git.
- Client `nucleo_g0b1re_client/src/sync.rs`: leds_mode/set_leds_mode, brightness/set_brightness, identify(Duration), clock_steering() (the connection's own auto steering, wire_weaver_client CLT-46, on by default), wait_clock_locked(timeout), clock_check() (shared_now vs PC UTC at mid round trip, ± rtt/2), clock_line().
- CLI: `g0b1re leds show|mode|brightness|identify`, `g0b1re clock [--watch N] [--timeout S]`. Builds; not run.

## Next

1. Board run (announce with `tpm work say g0-pindiag`, wait for go; it released the board last; its firmware is on it now): `just flash`, check defmt log, `g0b1re clock --watch 60`, leds commands, led on/off. Probe only 0483:374b:066AFF515754888367185041; never the J-Link.
2. Measure the residual honestly over a few minutes (and RTT round trips); write numbers into README.
3. Python: methods in `nucleo_g0b1re_py/src/lib.rs` (leds_mode, brightness, identify, clock_check returning a dict with state/residual_us/rtt_us) and `examples/clock.py` printing offset (slew) and residual; `just py-example clock`.
4. Release build size check (`just lint` builds release); clippy host + firmware.
5. FEATURES: FW-10 (breath), FW-11 (clock sync), API-4 (leds+clock), HOST/PY rows updated; CHANGELOG under [Unreleased]; README sections LED and clock.
6. Squash the wip commits into proper conventional commits; `git rm HANDOFF.md`; `just test --changed`, `just lint`; `tpm work ready`.

## Gotchas

- The API macro reads the workspace Cargo.lock: after adding a dep run `cargo fetch` at the root first.
- ww_si `i32` is not enabled in firmware: no `NumericValue::I32`.
- Two Nucleos for the in-phase demo are not available: one board with residual numbers is the accepted proof.
