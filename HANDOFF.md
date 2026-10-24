# HANDOFF: g0-device-suite (P2528#23oct-1258g)

Status 24 Oct 2026, ~14:00: code done and building, NOT yet run on the board. Branch rebased onto main 244f2a1 (v0.1.3). Last commits: 9091e74 (probe fix), 265b429 (device suite). `just test` (workspace) and clippy (host, firmware) passed before the rebase; re-run `cargo build` in firmware/ and the workspace once first.

## PROBE RULE (Roman, 24 Oct, after an incident)

- At ~13:10 a `timeout 25 cargo run` of this session (runner then had no `--probe`) ran while only the Donguru's J-Link (1366:0105) was attached; the Donguru's firmware got overwritten. NEVER touch the J-Link 1366:0105:000820102657.
- The Nucleo is back: ST-LINK V2-1 `0483:374b:066AFF515754888367185041` (PID checked with `probe-rs list`). Every probe-rs command / cargo run passes `--probe 0483:374b:066AFF515754888367185041`. `.env` (gitignored, local) has `G0B1RE_PROBE=066AFF515754888367185041`, so `just run|cnt|flash|attach` pass the full id. Check `probe-rs list` before each board session.
- 9091e74: runner `probe-rs run --chip STM32G0B1RE --probe 0483:374b`; just recipes pass `--probe 0483:374b[:$G0B1RE_PROBE]`, `set dotenv-load`. The client's `Probe::default()` only takes probes with USB id 0483:374b (`NUCLEO_PROBE`, `Probe::select("SERIAL" | "VID:PID[:SERIAL]")`); g0b1re `--probe` / `G0B1RE_PROBE` takes either form. Say this in the ready note.

## Done (265b429)

- API 0.2.0 (`just api-check` passes; 0.1.1 is refused with the right message): `device: Device` {firmware, last_reset, board, uid, label, counters, log, variant (property ro `Variant {dev_id, rev_id, revision: SiliconRevision {A, Unknown, future Other}, flash_kib}`), settings (`led_at_boot: bool` rw, `reset()`), boot (BootControl), dfu (`Dfu { node }`)}. led_on/led_off stay at the root. `just api-save` only at release.
- Firmware: `src/log.rs` (ww_defmt_logger + RTT tee, owns `rtt_init!`: up0 defmt, up1 ww_up, down0 ww_down; store in `.uninit`, pump every 10 ms), `src/boot.rs` (bedrock_rom_boot: `early()` first in main, `after_init` + rescue + reboot task + healthy after 10 s), `src/ww/device.rs` (all device handlers + consts), `src/ww.rs` (server loop: select3 of server/pump/settings, `poll_streams`, log detach on link down; handler_model async only for label/settings). memory.x BKPSRAM 0x10 + CNT_BKP 4 words (BKP4R = boot word). Settings: `led_at_boot` slot 1 (LED level at boot in main.rs), `reset_to_defaults`. bedrock_rom_boot + bedrock_crash pinned from GitHub embedded_bedrock 63f5fec (BLD-8 landed), no local patch.
- Board revision served: "C02", RevisionSource::Assumed (docs/board TOML: MB1360 rev C02); serial = uid hex.
- Client: `nucleo_g0b1re_client/src/device.rs` (board, uid, variant, counters/log via ww_report with ELF found by build id through cnt_core, follow_log, led_at_boot/set/reset_settings, boot_state, reboot, dfu_node, report); `Nucleo` holds a `ww_report::clients::Contract` built from `DynClient::from_cmd(raw.cmd.clone())`. New Error variants Device, Elf, Decode; `call_fallible` helper.
- CLI: firmware, board, uid, variant, counters [--reset ram|bkp] [--force], log [-f] [--force], settings show|led-at-boot on|off|reset, boot state|reboot [--updater], dfu, report [--force]; info shows board + chip line too. `--elf` doubles as the decode ELF.
- Python: board() dict, uid() list, variant() dict, counters() dict, reset_counters("ram"|"bkp"), log() lines, led_at_boot property, reset_settings(), boot_state(), reboot(updater=False) (disconnects), dfu_node(), report(). Internal helper renamed `nucleo()`.

## Board run 24 Oct ~15:00 (after the handoff, paused at tpm soft stop)

- Builds clean after the rebase (firmware dev, workspace). Flashed with `probe-rs run --probe 0483:374b:066AFF515754888367185041`: boot log OK (`boot: App, 1 boots not yet healthy`, `log store: session 10001 continued`, `boot: healthy (UpLongEnough)` at 10.0 s).
- g0b1re against the board works for info, firmware, board, uid, variant, label, last-reset. Found, to fix next:
  - variant: device id read as 0x6467, must be 0x467 (DEV_ID mask in `src/ww/device.rs` should be `idcode & 0xFFF`); then "unknown device" becomes the G0B1/G0C1 name.
  - `board` and `last-reset` (and the `last reset` line of `info`) print Rust Debug (`BoardSummaryOwned {..}`, `ResetRecordOwned {..}`): print plain lines like `info` does.
- Gotcha: `probe-rs run` without a TTY ignores SIGINT/SIGTERM after "Received Ctrl+C, exiting" (hangs in a futex): run it with output to a file and `kill -9` it; a `timeout` on `just run` leaves probe-rs behind. Flash of the dev build takes ~16 s.
- main moved to dbae06f (v0.1.4, g0-evo-check landed): `tpm work rebase` before ready.
- Still to run on the board: counters (+ --reset), log, log -f, settings, boot state, dfu, report, boot reboot, boot reboot --updater, led, label set; Python.

## Board run, part 2 (24 Oct ~15:30, paused at the second soft stop)

- Branch rebased onto main dbae06f with `git rebase --onto dbae06f efd35aa` (old tip kept as branch `keep/device-suite-1405`, parent's way; reset --hard was refused); the probe Fixed entry moved back under [Unreleased] (a7100d7).
- 18e436d: variant DEV_ID masked to 11:0 (now `STM32G0B1/G0C1 (0x467) rev A (0x1000), 512 KiB flash` on the board); `board_line`, `reset_lines`, `node_lines` in the client, used by g0b1re info/board/last-reset/dfu. Verified on the board.
- Checkpoint commit: `just run` and `just flash` add the ELF they flash with `cnt elf add` (shared dir ~/sync/ww-elf from ~/.config/ww/config.toml), so `g0b1re counters|log|report` decode from the repo root. `just flash` verified on the board; counters, `counters --reset ram`, log, label set/show, led on/blink/off, report, boot state (Confirmed), settings show, dfu all verified on the board.
- Just after a `probe-rs reset`, the first g0b1re calls failed with "LinkSetup was not received ... after several retries" (5 in a row), then all worked: retry once more later to see whether it repeats (boot timing?).
- OPEN, `log -f`: (a) starts with `--- 201 log messages lost (Store) ---` although `log` just printed the stored lines from 0.000 (follow resumes at pos 0, compare with ww_report::log::read which works); (b) the same frames printed twice and out of order (27.046 twice, then 26.076); (c) a SIGINT'd follow leaves the firmware to notice the host gone by PeerTimeout only. Look at ww_report/src/log.rs `read` (cursor) and examples/defmt_log in wire_weaver 059c3f8 for how to follow; a fault in ww_stream/ww_defmt_logger goes upstream (note for the parent), not worked around here.
- Still to run: settings led-at-boot on + reset (LED on at boot) + settings reset, boot reboot, boot reboot --updater (then `just flash`, dfu last result), Python (`just test-py`, a script), boot-loop rescue (or 🧪).

## Part 3 (24 Oct ~16:30)

- `follow_log` fixed (client device.rs `InOrder`): a resume from pos 0 comes as two runs (backfill = store, live) interleaved; one defmt decoder over both garbled/duplicated lines. Now pieces are put into position order (BTreeMap by pos), resends skipped, decoder reset after a Gap and on Resumed with a new session. Verified on the board: no duplicates, in order. TODO: a unit test for `InOrder` (push out of order, resend, gap).
- "--- N log messages lost (Store) ---" at the start is genuine: the reliable store drops what a host acknowledged, so after earlier reads the old positions are gone. Fine, maybe say so in the README.
- UPSTREAM (tell the parent, wire_weaver): `ww_report::log::read` (used by `g0b1re log`, `report`) has the same two-run problem: prints the live run's lines first (1.514 before 0.000). Fix belongs in ww_report (same in-order logic), not here.
- NEW BUG, reproducible: `timeout -s INT 15 g0b1re log -f` then the next g0b1re call -> the board had a Pin reset (boot 6 -> 7). SIGINT kills g0b1re with no clean disconnect; either the probe session is left in a state where the next attach resets (connect under reset?), or g0b1re/probe-rs resets on exit. Investigate: does `last-reset` alone after a killed follow reset it? Does Ctrl-C need a handler in the CLI that disconnects (tokio::signal::ctrl_c in select with follow_log, then board.disconnect())? That handler is the plain fix for (c) PeerTimeout too.
- Gotcha: a Donguru CMSIS-DAP probe (c0de:cafe-1:204B319B5431) is attached now as well; never touch it, all our commands pin 0483:374b.

## Next

1. Build check after rebase; `just run` on the board (full probe id!): boot log shows `boot: App, ...`, `log store: new session`, `boot: healthy (UpLongEnough)` after 10 s.
2. Every g0b1re subcommand against the board (stop `just run` first: one probe user): info, firmware, board, uid, variant (expect 0x467 rev A 0x1000, 512 KiB), counters (+ --reset), log, log -f, settings (led-at-boot on, reset board, LED on after boot; settings reset), boot state, dfu, report, boot reboot, boot reboot --updater (then probe-rs/`just flash` brings the firmware back; check `dfu` shows last result), label, last-reset. Python: `just py` / a quick script with the same calls; `just test-py`.
3. Boot-loop rescue: worth one test (e.g. a temporary panic early, 4 boots -> ROM; dfu node shows Recovery) or 🧪 with the reason. Gotcha written in src/boot.rs: 4 flashes within 10 s each also land in the ROM; next flash recovers.
4. README: a "Device" section with a step per item (the subcommands above), how the ROM bootloader is reached on a Nucleo (USB DFU on PA11/PA12 at CN10 morpho, not wired to a connector: a USB cable to those pins; else the probe always works; check AN2606 for G0B1's other ROM interfaces e.g. USART on PA2/PA3 = ST-LINK VCP, say only what is verified). Update the `g0b1re info` line and the Python example block.
5. FEATURES.md: ids API-3 FW-9 HOST-5 PY-2 (claimed earlier) with status; CHANGELOG [Unreleased]: Added (device suite, one entry per user-visible change), Changed (API 0.2.0 breaking: firmware/last_reset/label moved under device), and the probe Fixed entry is in already.
6. Before `tpm work ready`: drop the HANDOFF commits (2739adb, c942f8f and this one) from the branch (Roman's rule: no HANDOFF.md commits in what goes ready; own unpushed branch, rebase -i is not available: use `git rebase --onto` or recreate with cherry-picks) and `git rm HANDOFF.md`; `just test --changed`, `just lint`, `just test-py`. Ready note mentions the probe rule (runner and recipes pin 0483:374b).

## Gotchas

- PATH in this shell lacks ~/.cargo/bin and ~/.local/bin: `export PATH=$HOME/.cargo/bin:$HOME/.local/bin:$PATH`.
- `ww api scaffold` panics on this API crate (crate_walker todo!, git deps): write handlers by hand, the compiler lists what's missing.
- Probe in `variant()`: DBGMCU needs RCC_APBENR1.DBGEN (set in the handler); FLASH_SIZE at 0x1FFF75E0.
- ES0548 lists only REV_ID 0x1000 (rev A) for G0B1/G0C1.
