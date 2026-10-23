# HANDOFF: g0-device-suite (P2528#23oct-1258g)

Status 23 Oct 2026: research done, no code changed yet. Branch fast-forwarded onto g0-evo-check (b72ab9e, from gpd-omarchy). main has moved to 90fae0b (cnt-runner, v0.1.2): take it up with `tpm work rebase` when touching the same files.

## Findings

- bedrock_rom_boot (embedded_bedrock s/23oct2026-stm32-rom-boot 174c24c) with feature `ww-dfu` does not resolve as a git dependency: its ww_dfu / wire_weaver are path deps to `../../wire_weaver` ("no matching package named wire_weaver"). Without `ww-dfu` it resolves. Fix is BLD-8 (session bedrock-git-deps, ready): stm32-rom-boot must be rebased onto it. Parent told. Until then: develop against a temp checkout of rom-boot + BLD-8 (uncommitted `[patch]`/path override), commit the git form.
- Model for everything: Donguru (`~/git/typec_dongle`): `donguru_api` `Device` sub-trait (firmware, last_reset, board, uid, label, counters, log, variant, settings, boot, dfu.node), firmware `fw/donguru/src/ww/device.rs`, `ww/boot.rs`, `log.rs` (ww_defmt_logger with RTT tee, PersistentRamRing store in `.uninit`, pump every 10 ms from the server task, `poll_streams`), `cnt = "0.5"` (counters_ram_buffer, ram_used_words, SIGNATURE_VERSION).
- Moving firmware/last_reset/label under `device` is breaking: API 0.1.0 -> 0.2.0 (pre-1.0 minor bump), through `just api-check`, then `just api-save` at release.
- Host side: ww_report (wire_weaver) decodes counters and the stored log from global-trait clients; `Commander` is Clone, so `DynClient::from_cmd(cmd.clone())` + `ww_report::clients::Contract::new` works on the Nucleo's connection. Log follow mode: typed `raw.device().log().frames_resume(..)` as in `donguru-core/src/log.rs`.
- Board on this PC answers: DBGMCU_IDCODE 0x10006467 (DEV_ID 0x467 G0B1/G0C1, REV_ID 0x1000), FLASH_SIZE 0x0200 (512 KiB), package reg 0x1FFF7500 = 0x03010307. Variant plan: typed struct from DEV_ID, REV_ID (enum with Other) and flash size; check the REV_ID table in ES0548.

## Next

1. API (task 1): `Device` sub-trait + `Dfu`, `Settings` (what settings a Nucleo has: at least `reset`), variant type; bump to 0.2.0.
2. Firmware: log.rs (rtt_init moves into it: up 0 defmt tee, up 1 ww_up, down 0 ww_down), cnt 0.5, bedrock_rom_boot wiring (early() first, after_init(), rescue on Start::Rescue, reboot_when_asked task, healthy_watch 10 s: no USB, so UpLongEnough, or mark healthy when a host connects over RTT), uid/board/variant consts.
3. Client / CLI / Python methods, README steps, board run, FEATURES (API-3 FW-9 HOST-5 PY-2 claimed), CHANGELOG.
