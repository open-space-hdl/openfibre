# Changelog

The notable changes of OpenFibre. The versions follow semantic versioning: the versions 0.y.z were verified by
simulation (TRL 3), and 1.0.0 is the first release at TRL 4 (tested on hardware in a reference system; the roadmap
states the scope). A major version marks an incompatible change of ports, stream formats, generics or the register
map, a minor version a feature and a patch version a fix.

## [Unreleased]

## [1.0.0] - 2026-12-01

First release at TRL 4: the configuration of the reference system spfi_compress (4 lanes, 2 virtual channels,
6.25 Gbit/s per lane, `ofb_pa_gty` on the Versal GTY) was tested on hardware in the laboratory; every other
configuration and function stays at TRL 3. The HDL, the testbenches, the ports, generics, stream formats, the register
map (version 10) and the Open Logic pin (4.8.0-ft.2) are those of 0.1.5, the release that ran in the hardware test;
the major version marks TRL 4, not an incompatible change. The verification of 0.1.5 therefore applies: 427 of 427
tests in GHDL and in QuestaSim with code coverage, `lint/synth_check.py` with 15 configurations, and the code coverage
of [coverage.md](docs/coverage.md). The GHDL regression runs again in the CI of the release pull request.

Known limitations from the hardware test, described in the section Technology readiness of the
[roadmap](docs/roadmap.md#technology-readiness): the alignment watchdog of the Multi-Lane layer expires once at most
full link starts and restarts the active lanes without data loss; `LANE_STATUS.CDR_LOCK` reads 0 on the Versal GTY
([issue 57](https://github.com/open-space-hdl/openfibre/issues/57)); `LANE_REASONS` shows another value at every read.

### Changed

- Technology readiness level 4 for the configuration of the reference system spfi_compress (4 lanes, 2 virtual
  channels, 6.25 Gbit/s per lane, `ofb_pa_gty` on the Versal GTY): hardware test on the AMD VCK190 evaluation kit
  against a commercial SpaceFibre interface, 23 of 23 test cases passed, timing met. README badge and status, and the
  section Technology readiness of the roadmap with the scope, what TRL 4 does not cover, the known limitations from
  the hardware test and the steps to TRL 5.
- Documentation of the alignment watchdog of the Multi-Lane layer (ML-AL-11) at a link start. The user guide
  (section 10) no longer states that the default bound lies far above the alignment time after a link start: on the
  VCK190 hardware the watchdog expires once at most full link starts, restarts the active lanes and costs no data
  and no link reset, while the simulation of these starts never reaches the bound; the cause is open. The user guide
  states what an integrator should expect and count, the specification and the architecture of `ofb_multilane` state
  that the sums run from the first active lane at a link start, the verification report of `ofb_core` states when
  TC-CORE-03 reads ML_ALIGN_TIMEOUTS, the hardware test procedure of `ofb_vck190` accepts one expiry at a link start,
  and the roadmap lists the open observation. No change of the design.

### Fixed

- `ofb_pa_gty`: the transmitted PRBS pattern (`Phy_PrbsTxSel`) reached the wizard ports `ch_txprbssel` without a
  register. The majority voters of the MIB crossing to `LaneClk` therefore drove the synchronisers that the wizard
  places on each bit into `FreeRunClk` through combinational logic (AMD `report_cdc`: CDC-10, one per bit and lane).
  The pattern now passes a register of `LaneClk` first, as the serial loopback enables do: four registers per lane,
  one `LaneClk` cycle of latency on a static control, no other change of behaviour. The checked pattern is
  unchanged. The architecture of `ofb_pa_gty` describes the crossing, its single event upset behaviour and why the
  selection is quasi-static; the user guide (section 6) states that TX_PATTERN and RX_PATTERN change only while the
  lane carries no traffic and that a count reset follows every change. Ports, generics and the register map are
  unchanged.

## [0.1.5] - 2026-11-18

Patch release. The flags of bandwidth use of the management information base are defined from the reset on, also
when the core clock starts long after the reset, and Open Logic is pinned to 4.8.0-ft.2 (1f4a6c3), based on Open
Logic 4.8.0; none of the Open Logic files that OpenFibre uses changes. Ports, generics and the register map are
unchanged.

### Changed

- Open Logic pinned to `4.8.0-ft.2` (1f4a6c3), based on Open Logic 4.8.0 (was `4.7.0-ft.11`, 227eecd). None of the
  Open Logic files that OpenFibre uses changes: the 34 files that the synthesis sources and the testbenches depend on,
  `olo_intf_sync` of the reference design and the scoped constraints that its build reads are identical at both tags.
  The new tag changes `olo_axi_master_full`, `olo_base_arb_wrr` and `olo_base_dyn_sft` and adds
  `olo_ft_reset_ctrl_axi`, which OpenFibre compiles but does not use, and changes the area `fix`, which it does not
  compile. `olo_base_crc` evaluates `In_Last` and `In_Be` only for an accepted beat since 4.7.0-ft.11; its source is
  the same at both tags.

### Verification

- GHDL: the full regression in the CI of the release pull request, 427 of 427 at 11be07f (run 44305107474).
- QuestaSim (time resolution 1 fs): the full regression with code coverage at 11be07f, 427 of 427. `ofb_mib.vhd`
  has one more statement and one more branch than in release 0.1.4, both covered; every other file has the numbers
  of release 0.1.4. Statements 3338/3340, branches 1636/1647, state machine states 43/43 and transitions 92/92; the
  misses are the items justified in [coverage.md](docs/coverage.md), section 4.
- `lint/synth_check.py` (synthesis of `ofb_core` with GHDL) at 11be07f: the 15 configurations synthesise without
  error and without inferred latch, the 11 values outside the generic ranges are rejected.
- AMD Vivado simulator with the transceiver model: not repeated. `ofb_pa_gty` and `ofb_vck190` are unchanged since
  release 0.1.4, and their testbenches do not read the flags of bandwidth use.
- Vivado build: not repeated. The change is the connection of `Out_RstOut` and the clear of the settle counter in
  the management clock domain; the comparison of resources and timing follows with the next hardware build of a
  reference system of the family.

### Fixed

- `ofb_mib`: the flags of bandwidth use (VC_BW_OVER, VC_BW_UNDER) took the status of the core clock domain from 31
  management clock cycles after the reset on, also when the core clock had not run yet. With a core clock that starts
  long after the reset, as the transmit clock of a transceiver after its power-up, the flags took the output of the
  status crossing before its first transfer (undefined in simulation, the power-up value of its registers in
  hardware) and kept it until they were cleared. The flags now take the status from 31 cycles after the end of the
  reset of the crossing on, which lasts until the core clock domain has left its own reset (MG-CC-02). In a system
  simulation, an RMAP reply that carried the undefined flags failed the CRC-16 check of the far end on every
  retransmission: the link stayed initialised and the reply never arrived. New test case TC-MG-13; TC-CORE-26 reads
  both registers after the start of the cores. Ports, generics and the register map are unchanged.
- Documentation website: builds with Python-Markdown 3.11.3 (heading anchors hook takes the new optional argument;
  markdown pinned).

## [0.1.4] - 2026-10-25

Build and timing release of the VCK190 reference design, with the QuestaSim regression and the code coverage
measurement of all changes since 0.1.0. Laboratory builds of 0.1.1 to 0.1.3 lost the clock pair constraints between
the lane clock and the clocks of the CIPS (the reference clock constraint was read after them): the crossings were
timed as synchronous paths and the hold of `clk_pl_0` was not analysed. 0.1.4 reads the reference clock first, stops
the build on a constraint that did not apply or on a missed timing, closes the remaining lane clock path (admission
register of the error recovery buffer, one more core clock cycle from admission to transmission) and pins Open Logic
4.7.0-ft.11. Ports, generics and the register map are unchanged.

### Changed

- Open Logic pinned to `4.7.0-ft.11` (was `4.7.0-ft.9`). Relevant to OpenFibre: the scoped constraint of the
  distributed RAM read path (`olo_base_ram_sdp.tcl`) also matches the first read registers that synthesis retimes
  and reports a RAM without a capture register as olo_base_ram_sdp-1; `olo_base_crc` evaluates `In_Last` and
  `In_Be` only for an accepted beat. OpenFibre drives `In_Last` = '1' and a partial `In_Be` only together with
  `In_Valid` = '1' (column encoder and decoder of the Multi-Lane layer), so the CRCs are unchanged. The constraint
  integrity check of `ofb_vck190` expects no known exception any more (was 32 messages of that Open Logic
  constraint) and treats olo_base_ram_sdp-1 as a constraint that did not apply.
- `ofb_dl`: the error recovery buffer registers each admitted data word with its row write, the commit of its item
  and the error injection command and writes the row one cycle later (DL-ER-09). In the laboratory build the path
  from the read register of an output VC buffer through its ECC decoder, the VC multiplexer of the admission and the
  ECC encoder of the buffer RAM missed the lane clock period (worst slack -0.620 ns at 156.25 MHz); the register
  splits it. Every item reaches the transmitter one core clock cycle later (the transmit path is store and
  forward; the core clock is the lane clock in `ofb_vck190`); the admission sees the same free space, and no port,
  generic or register changes. New test case TC-DL-32 (items read right after their commit, error injection and
  NACK across the stage).
- `ofb_vck190`: `tcl/build.tcl` also stops the build when the design misses timing (worst setup or hold slack below
  0), after the results are written ("BUILD FAILED"; the timing line of `build_info.txt` says "TIMING NOT MET").
- Verification: `python tools/compliance.py --check` also fails when `docs/compliance.md` is out of date (the matrix
  is generated in memory and compared with the file), and the CI runs the check, with a step that shows that a stale
  matrix fails it. The generated matrix is reproducible: test case entries of the same group and number (test names
  with their test case in brackets) were ordered by the iteration order of a set, which changes with the hash seed
  of every Python process.
- Verification: new test cases of the reset sequencer of `ofb_pa_gty`, found by the code coverage of this release:
  TC-PA-26, a reset of the sequencer in each state of the sequences (the reset in 11 of the 12 states was untested),
  and TC-PA-27, a receiver reset request in each state of a receiver reset, which is dropped (PA-RS-04; the drop was
  tested in one of the six states).

### Verification

- QuestaSim (time resolution 1 fs): the full regression at c413cc4, 424 of 424 with code coverage and 424 of 424
  without; `ofb_pa_gty_lane_rst_tb` with TC-PA-26 and TC-PA-27 at 23cee55, 8 of 8 in both modes (the design sources
  of both commits are identical). The code coverage measures every change since release 0.1.0
  ([coverage.md](docs/coverage.md)): every statement, branch, state machine state and transition is covered except
  the seven branches and two statements of release 0.1.0 and four branches of the behavioural model, each justified.
- GHDL: the full regression in the CI of the release pull request, on the released tree; 424 of 424 at c413cc4
  (run 40123879318), 425 of 425 at 6e8b270 with TC-PA-26 (run 40145201482), 426 of 426 at 23cee55 with TC-PA-27
  (run 40155527421).
- AMD Vivado simulator with the transceiver model, 11 of 11 runs at c413cc4: the tests of `ofb_pa_gty`, `ofb_pa_gty`
  with two cores (one to four lanes, the lane restarts) and `ofb_vck190` (records in the verification reports of
  `ofb_pa_gty` and `ofb_vck190`). The later commits change testbenches and documents only.

### Fixed

- `ofb_vck190`: the clock pair constraints of `ofb_vck190.xdc` were lost in every build since the reference clock
  became selectable (release 0.1.1): `tcl/build.tcl` read the clock constraint of the reference clock after
  `ofb_vck190.xdc`, so the lane clock, derived from it through the transceiver, did not exist when the constraints
  were read. The crossings between the lane clock and the clocks of the CIPS were timed as synchronous paths (setup
  violations of more than 5 ns), and the two constraints with `clk_pl_0` covered every path of that clock, so its
  hold was not analysed. The script now reads the clock constraint first (processing order EARLY).
- `ofb_vck190`: `tcl/build.tcl` checks the constraint integrity (`tcl/build_checks.tcl`) and stops the build when a
  constraint did not apply in synthesis or implementation or when TIMING-6, TIMING-7 or TIMING-47 report a clock pair
  without its constraint; the known Open Logic constraint of the retimed distributed RAM read register is counted as
  the one exception. The timing summary (TIMING NOT MET or timing met) goes to the console and to `build_info.txt`,
  with `results/constraint_check.txt`. The CI runs the checks on excerpts of logs and reports
  (`tcl/test/build_checks_test.tcl`).
- `ofb_vck190`: `tcl/build.tcl` sets `XILINX_LOCAL_USER_DATA=no` for the runs of `launch_runs` (AMD AR 63253). On a
  fresh installation of Vivado the runs that start at the same time create the user directory of the Tcl Store
  together, and one of them can fail at start-up with Common 17-1257 ("Failed to create directory") and
  "tclapp::load_apps failed".

## [0.1.3] - 2026-10-24

The transceiver handling of `ofb_pa_gty` follows the recommendations of the transceiver documentation (AM002, PG331,
PG442) more closely. In the laboratory, with releases 0.1.1 and 0.1.2, no lane of the VCK190 design reached Active
with the far end used there: the transmitters were ready and the receivers bit-synchronised, but the lanes stayed in
Started (LANE_TIMEOUT_COUNT saturated at 0xFFFF) and never received 1023 words without error after INIT1. All
interface changes are additive (new registers in reserved fields of register map version 9, new ports with defaults);
the generic `InitTimeoutWords_g` moved from the internal units `ofb_lane` and `ofb_lane_init` to `ofb_core`, where it
is the reset value of LANE_INIT_TIMEOUT.

### Added

- `ofb_pa_gty`: entire receiver reset of one lane, the other lanes undisturbed (PA-RS-04): GTRXRESET with
  PCSRSVDIN[10] in sequential mode, all reset masks and PCSRSVDIN[9:8] held until RXRESETDONE (AM002, receiver reset in
  response to a GTRXRESET pulse in full sequential mode), the reset AM002 recommends after the remote end powers up,
  after electrical idle and after connecting the line. It runs when a lane leaves the states that use the line (CDR
  enable falling) and on a command per lane; the words of the lane are not valid while it runs. Optionally a CDR reset
  only. Every wait for the transceiver is bounded, with a timeout event (PA-RS-05). Transmit buffer reset after a
  transmit buffer error (PA-RS-06). CDR hold while the receiver reports electrical idle (PA-IF-04). Status per lane:
  RXRESETDONE, receiver reset in progress, CDR lock, electrical idle, transmit buffer error, receiver reset events
  (PA-ST-03). New generics `RxRstDoneCycles_g`, `CdrWaitCycles_g`, `RxRstGapCycles_g`, configuration inputs
  `Cfg_RxResetOnDisc`, `Cfg_RxResetCdrOnly`, `Cfg_CdrHoldIdle`, `Cfg_PcsRsvdIn`, the command `Cmd_RxReset` and the
  status outputs. The reset sequences of a lane are one entity, `ofb_pa_gty_lane_rst`, used by both architectures.
- Register map version 10 (ID 0x0FB1000A): LANE_INIT_TIMEOUT (0x07C, initialisation timeout of the lanes), PA_CTRL
  (0x080, receiver reset on disconnection, CDR-only reset, CDR hold, PCSRSVDIN), LANE_CTRL bit 18 RX_RESET, LANE_STATUS
  bits 27:24, LANE_EVENTS bits 7:4 with IRQ_MASK bits 23:20, LANE_TIMEOUT_COUNT bits 31:16 RX_RESETS (completed
  receiver resets, saturating). Every new field was reserved in version 9.
- `ofb_core`: generic `InitTimeoutWords_g` (reset value of LANE_INIT_TIMEOUT, default 5000, the value of the
  standard) and the control and status ports of the receiver reset (`Phy_RxResetOnDisc`, `Phy_RxResetCdrOnly`,
  `Phy_CdrHoldIdle`, `Phy_PcsRsvdIn`, `Phy_RxResetCmd`; inputs `Phy_RxBufErr`, `Phy_TxBufErr`, `Phy_RxResetDone`,
  `Phy_RxResetBusy`, `Phy_CdrLock`, `Phy_RxElecIdle`, `Phy_EvRxReset`, `Phy_EvRxResetTimeout` with default 0).

### Changed

- `ofb_pa_gty`, transceiver wizard (`tcl/ofb_gtw.tcl`): user clock from TXPROGDIVCLK (156.25 MHz from the LCPLL);
  comma mask 0011111111; clock correction periodicity setting 2000 (the Lane layer still sends SKIP every 5000 words,
  ECSS 5.5.3d); elastic buffer reset on comma alignment; out-of-band detection enabled (receive electrical idle for the
  CDR hold); the channel reset, CDR and debug ports for the reset sequences. PCSRSVDIN is 0x0360 outside the reset
  sequences (bits 9:8 set and bit 10 clear, as the reset sequences require), a transceiver setting for laboratory use
  that PA_CTRL can change at run time; the wizard ties it to 0x0240. The line driver settings of the wizard
  (TXDIFFCTRL 11001, TXMAINCURSOR 77, no pre-cursor or post-cursor) are used unchanged.
- `ofb_lane`: the initialisation timeout is the input `Cfg_InitTimeout` (24 bits, words, default 5000) instead of the
  generic `InitTimeoutWords_g`.
- `ofb_vck190`: initialisation timeout of 468750 words (3 ms) and a receiver reset at every restart of a lane (no gap),
  so a restarted lane stays in Started while its receiver resets; a documented deviation from ECSS 5.5.2.6b.1
  (specification of `ofb_vck190`, section 5). The adapter and the core are connected with all new ports.
- Behavioural model `ofb_pa_gty(mdl)`: the reset sequencer of `struct`, the receiver reset with the control fields
  `RxResetTime` and `RxResetHang`, and the transmit buffer error `TxBufErrReq`.
- `lint/synth_check.py`: the configuration of the watchdog bound 1024 sets the join hold to 1024 (the default of 8192
  exceeds the watchdog, which the Multi-Lane layer rejects); the bounds of `InitTimeoutWords_g` are synthesised.
- Verification: the test end (`ofb_tb_pkg.ofbTestEnd`) compares the alert counters of every level itself and ends
  the simulation with a failure, whatever the stop limits of the test.

### Verification

- GHDL: the full regression in the CI of the release pull request, on the released tree; 423 of 423 in the CI of the
  feature pull request (runs 39987693049 and 40060386480). New tests: the reset sequencer (TC-PA-19 to TC-PA-24), the
  receiver reset with the behavioural model (TC-PA-25), the MIB registers of the receiver reset (TC-MG-12, RX_RESETS
  saturation in TC-MG-09), the core through the adapter models (TC-CORE-37), the initialisation timeout from the
  input (TC-LN-54). A mutation check of the new logic killed 21 of 21 mutants.
- AMD Vivado simulator with the transceiver model, with the wizard instance created again by the changed
  `tcl/ofb_gtw.tcl`, 11 of 11 runs on a tree that differs from the released one in Markdown files and two comment
  lines: the tests of `ofb_pa_gty`, `ofb_pa_gty` with two cores (one to four lanes; the lane restart with the entire
  receiver reset, also with the settings of `ofb_vck190`) and `ofb_vck190` (records in the verification reports of
  `ofb_pa_gty` and `ofb_vck190`). The entire receiver reset of one lane takes about 6.3 us in the model.
- The QuestaSim regression and the code coverage were not repeated; the changed lines are listed in
  [coverage.md](docs/coverage.md), section 6.

## [0.1.2] - 2026-10-23

### Fixed

- `ofb_pa_gty`: the receive elastic buffer of a lane was never reset; the lane initialisation depended on the buffer
  recovering by itself after the recovered clock had become stable. The adapter now resets the buffer of a lane
  alone (RX component reset in single mode, as AM002 recommends) after an overflow or underflow and once per lane
  start at the first comma alignment within a window after the start. The words of the reset window (a fixed
  length of 1.52 us) are not passed to the Lane layer; after the window the words pass as without the reset, so a
  frame across the window is recovered by a retry and an idle line still reaches the Lane layer as RXERR words
  (PA-RS-03).

### Changed

- `ofb_pa_gty`: new generic `RxBufReset_g` (default true; false keeps the behaviour of 0.1.1). The transceiver
  wizard instance enables the optional ports `ch_gtrxreset`, `ch_rxresetmode`, `ch_rxpcsresetmask`,
  `ch_rxpmaresetmask` and `ch_rxbyterealign`. `ofb_vck190` keeps the default.
- Behavioural model `ofb_pa_gty(mdl)`: with `RxBufReset_g` a receive buffer restarts at its start level after an
  overflow, every buffer error withholds the words of the reset window, and a running buffer reports a buffer error
  when the line becomes idle, as the transceiver model; the new field `BufErrReq` of the control record forces a
  buffer error. A reset during the reset sequence starts the sequence again; a reset of the transmitters restarts
  the PRBS generator, as the transmit PCS of the transceiver.
- Open Logic 4.7.0-ft.9 (none of the Open Logic units that OpenFibre uses changed from 4.7.0-ft.6).

### Verification

- GHDL: the full regression in the CI of the release pull request, on the released tree, with the new test of a
  forced reset of the receive buffer during traffic (TC-CORE-36). AMD Vivado simulator with the transceiver model,
  every run on the released tree: the tests of `ofb_pa_gty` (with the forced buffer errors of TC-PA-07),
  `ofb_pa_gty` with two cores (one to four lanes, lane restart through an idle line) and `ofb_vck190` (records in
  the verification report of `ofb_pa_gty`). The QuestaSim regression and the code coverage were not repeated; the
  changed lines are listed in [coverage.md](docs/coverage.md), section 6.

## [0.1.1] - 2026-10-22

### Fixed

- `ofb_multilane`: with three or four lanes, a lane that entered Active after the other lanes when the link started
  caused a realignment after the Data Link layer had started to send. The words in flight were replaced by RXERR and
  recovered by a retry, which showed as a sequence error (DL_ERRORS bit 3) and in DL_RETRIES at both ends; no data was
  lost. Present since 0.1.0. The Multi-Lane layer now holds the rows of the Data Link layer while an enabled lane is
  still initialising (join hold, ML-LM-17).
- `ofb_pa_gty`: NoSignal is always de-asserted (ECSS-E-ST-50-11C 5.4.2.4b.1). It came from the receive electrical
  idle of the transceiver, which in this configuration is a static 0 and cannot detect data above 2.5 Gbit/s; a lost
  signal reaches the Lane layer as RXERR words. An end with AutoStart only now leaves Wait at once.
- `ofb_pa_gty`: the receiver CDR runs in every lane state. It was held while the Lane layer disabled it, which the
  standard only recommends; a running CDR keeps the receiver locked between initialisation attempts.

### Changed

- `ofb_core`: new generic `LaneJoinHoldWords_g` (lane clock cycles, default 8192, at most `AlignTimeoutWords_g`
  while the alignment watchdog is on): the bound of the join hold; 0 keeps the behaviour of 0.1.0.
- `ofb_vck190`: the transceiver reference clock is selected when the image is built: the Si570 at 100 MHz (default,
  the frequency it runs at after power-up, so nothing has to be programmed on the board) or the 8A34001 at 156.25 MHz.
  `tcl/build.tcl` has a step `rtl` and collects the device image, the reports, the invalid constraints and
  `build_info.txt` in `results/` of the project directory.
- Behavioural model `ofb_pa_gty(mdl)`: `NoSignalNever` (default) replaces `NoSignalSequence`, the field
  `NoSignalTime` is removed, and `Phy_CdrEnable` has no effect.
- Documentation build: selectolax 1.0.0, so that the MkDocs site shows its images.

### Verification

- GHDL: the full regression in the CI of the release pull request, on the released tree. AMD Vivado simulator with
  the transceiver model: the tests of `ofb_pa_gty`, `ofb_pa_gty` with two cores (one to four lanes, lane restart) and
  `ofb_vck190` on the release tree.
  The QuestaSim regression and the code coverage were not repeated for this release; the changed lines are listed in
  [coverage.md](docs/coverage.md), section 6.

## [0.1.0] - 2026-10-18

First release: SpaceFibre core `ofb_core` per ECSS-E-ST-50-11C (Network interface, Data Link, Multi-Lane and Lane
layers, management information base), the Physical adapter `ofb_pa_gty` for the AMD Versal GTY with its behavioural
model, and the reference design `ofb_vck190`. TRL 3: verified by simulation (GHDL and QuestaSim, code coverage).
