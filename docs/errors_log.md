# Errors log

My running log of RTL bugs, tool trouble, board bring-up, and the times the tests or docs gave the wrong impression. I put the early entries together from commits, test logs, board notes, and Codex chats. Each one has an E-number and ends with what fixed it or where it stands.

## Still open

The details are in the dated entries below.

- [E-07](#e-07-vivado-drc-warnings-carried-over-to-the-nexys-build) — Vivado still reports configuration-voltage and block RAM warnings.
- [E-10](#e-10-the-pdf-regeneration-command-outlived-its-script) — `make docs` calls a script that was removed.
- [E-14](#e-14-the-led-demo-could-only-prove-a-smoke-test) — The Nexys passed the directed program. Physical fault injection and retirement tracing remain unverified.
- [E-25](#e-25-the-pipeline-guide-fell-behind-the-verification-record) — The checked-in pipeline guide still describes the pre-UVM, pre-board state.
- [E-27](#e-27-uvm-random-programs-never-generated-and) — Both recorded seeds skipped `AND` in the randomized instruction block.
- [E-28](#e-28-the-scoreboard-cannot-see-every-register-write) — Register results are checked through their visible effects.

---

## 2026-08-19 — Multicycle core bring-up

<a id="e-01-lui-used-a-register-value-as-an-alu-operand"></a>

**E-01. `LUI` read a register it didn't need.** Code review caught `LUI` taking its left ALU input from the register file. Those bits are part of the immediate in a U-type instruction, so the result could pick up a stray register value.

**Fix.** Added a decoder control to force the left input to zero. The Icarus directed program wrote `0x600d600d`. [Bring-up record](debug_log.md#2026-08-19) · [Decoder](../rtl/rv32i_decoder.sv)

<a id="e-02-icarus-installation-stalled-on-windows"></a>

**E-02. The Icarus installer hung.** The package manager didn't offer a per-user install, and the silent installer sat there without finishing.

**Workaround.** Stopped the installer, unpacked the SHA-256-verified package, and ran Icarus 12 from there. The ALU, directed-core, and nine-trap benches passed. [Bring-up record](debug_log.md#2026-08-19)

<a id="e-15-the-first-yosys-front-end-rejected-a-systemverilog-import"></a>

**E-15. Yosys choked on `import`.** The WebAssembly build stopped at `unexpected TOK_IMPORT` in `rv32i_alu.sv`. There was no packaged YoWASP Slang front end available, and the first `pyslang` probe looked for `Compilation` in the wrong place.

**Workaround.** Used `pyslang.ast.Compilation` for elaboration and Icarus for simulation. The later OSS CAD synthesis run used Yosys with `read_slang`. [Lint script](../scripts/lint_sv.py) · [Bring-up record](debug_log.md#2026-08-19) · [OSS CAD report](synthesis_and_performance.md)

<a id="e-26-slang-rejected-the-mix-of-timed-and-untimed-design-units"></a>

**E-26. Slang found nine timescale errors.** The benches set a timescale and some of the RTL and assertions left it implicit. Slang rejected the mix.

**Fix.** Put `1ns/1ps` on the remaining design units. All 12 files elaborated with zero errors and warnings. [Example RTL header](../rtl/rv32i_core.sv) · [Bring-up record](debug_log.md#2026-08-19)

<a id="e-24-icarus-warned-that-the-directed-hex-file-was-shorter-than-ram"></a>

**E-24. Icarus complained that the HEX file was too short.** The directed image has 147 words and the bench allocates 1,024, so `$readmemh` warned about `[0:1023]`. The program still ran to the pass signature.

**Result.** The warning is for the unused tail of RAM. In E-20, XSim couldn't open the file at all. [E-20](#e-20-xsim-hit-three-setup-failures-before-the-directed-test-ran) · [Directed bench](../tb/tb_core_directed.sv) · [Bring-up result](debug_log.md#2026-08-19)

<a id="e-16-the-guide-builder-was-missing-its-svg-dependency"></a>

**E-16. The PDF build was missing an SVG library.** CairoSVG couldn't load native Cairo. The ReportLab build got farther, then stopped because `svglib` was missing.

**Fix.** Installed `svglib` in the PDF runtime, rebuilt both guides, and checked all eight rendered pages. E-10 tracks the later removal of the builder. [E-10](#e-10-the-pdf-regeneration-command-outlived-its-script) · [Python dependencies](../requirements-dev.txt)

## 2026-09-01 — Cocotb, waveforms, and CI

<a id="e-03-apple-clang-could-not-compile-the-verilator-harness"></a>

**E-03. Apple Clang wouldn't build the cocotb harness.** The first Verilator build didn't select C++14 or newer.

**Fix.** Asked the runner for C++17. Both cocotb tests passed in 5.11 µs of simulated time and wrote an FST trace. [Build record](debug_log.md#2026-09-01) · [Original runner](https://github.com/kroix-ovo/rv32i-sv-core/blob/65f5298bac198eb3daa0175de532481cea24d520/scripts/run_cocotb.py)

<a id="e-04-the-gtkwave-launcher-failed-on-a-missing-perl-module"></a>

**E-04. GTKWave wouldn't open the trace from the shell.** Homebrew's launcher was an old Perl wrapper that needed `Switch.pm`. The app binary loaded the FST and saved signal layout in `--exit` mode.

**Workaround.** `open_wave.sh` uses the app binary on macOS when it's available and falls back to `gtkwave` elsewhere. [Build record](debug_log.md#2026-09-01) · [Waveform launcher](../scripts/open_wave.sh)

<a id="e-05-ci-was-still-set-up-for-the-old-test-suite"></a>

**E-05. CI failed twice after adding cocotb.** The first workflow installed only Icarus. The second added the Python dependencies and the OS package for Verilator, and it still failed. GitHub kept the run results, but the detailed logs expired.

**Fix.** Kept the Python dependencies and pinned Verilator to 5.048. The next run passed. [First failed run](https://github.com/kroix-ovo/rv32i-sv-core/actions/runs/33511013562) · [Second failed run](https://github.com/kroix-ovo/rv32i-sv-core/actions/runs/33511122782) · [Passing run](https://github.com/kroix-ovo/rv32i-sv-core/actions/runs/33511246207)

## 2026-09-03 — Windows regression and JTAG prototype

<a id="e-17-the-windows-test-runner-could-not-start"></a>

**E-17. The Windows test runner couldn't get to Icarus.** PowerShell blocked the unsigned script. A process-scoped launch got it running, then `iverilog` was missing from `PATH`. One extracted copy also failed to load `system.vpi`. The missing-`PATH` problem came back on the cocotb rerun during UVM work.

**Workaround.** Used a working Icarus install, passed `-Iverilog` and `-Vvp` to the SV runner, and put its bin directory on the cocotb process's `PATH`. The core regressions ran. [PowerShell runner](../scripts/run_tests.ps1) · [Verified commands](uvm_verification.md#run)

<a id="e-18-icarus-rejected-enum-ternaries-in-the-early-jtag-tap"></a>

**E-18. Icarus wanted a cast on the JTAG state transitions.** Slang accepted the TAP's enum-valued ternaries. Icarus rejected them.

**Fix.** Used explicit branches. IDCODE, DEBUG_PC, BYPASS, and five-clock reset passed in Icarus. The TAP and bench later moved to their own repo. [Standalone JTAG project](https://github.com/kroix-ovo/jtag_4_rv32i)

## 2026-09-05 to 2026-09-25 — Synthesis and the five-stage pipeline

<a id="e-06-the-pipeline-made-the-original-performance-numbers-easy-to-misread"></a>

**E-06. The old performance numbers stuck around after the pipeline rewrite.** The 282- and 501-cycle counts came from the multicycle core in two simulated memory setups. The 47.5 and 26.7 MIPS figures used an assumed 100 MHz. The five-stage core's 521 cycles came from a separate directed run.

**Fix.** Marked the OSS CAD report as historical and linked to the pipeline's routed results. A speedup claim needs a run with matching test and memory conditions. [Multicycle report](synthesis_and_performance.md) · [Pipeline report](pipeline_vivado_report.md) · [PR #1](https://github.com/kroix-ovo/rv32i-sv-core/pull/1)

<a id="e-07-vivado-drc-warnings-carried-over-to-the-nexys-build"></a>

**E-07. Vivado still had 26 DRC warnings. (open)** The Arty route met 10 ns with +0.681 ns setup slack. The later Nexys demo and self-test met it with +0.170 ns and +0.292 ns and carried the same warning categories. The Nexys demo had one unset configuration-voltage warning, four RAMB output-register advisories, 20 reported RAMB async-control warnings, and one warning that the report hit its rule limit.

**Fix so far.** All three builds produced bitstreams. The warnings still need review. [Arty implementation report](pipeline_vivado_report.md#implementation) · [Nexys demo DRC report](evidence/2026-10-13/raw/build/board/2026-10-13/nexys/rv32i_nexys_a7.runs/impl_1/nexys_a7_100t_top_drc_routed.rpt) · [Board build results](board_test_2026-10-13.md)

<a id="e-19-cocotb-coverage-still-expected-the-multicycle-state-machine"></a>

**E-19. Cocotb was still looking for the old CPU states.** Once `debug_state_o` became a pipeline status signal, the directed test failed looking for an execute-to-memory transition. The new hazard test also failed twice. First it filled only two of the four tracked positions. Then it hit the occupancy target but never saw a RAW stall.

**Fix.** Counted stage valids, dependencies, and memory waits. The hazard bench gives the first five fetches zero wait states and uses seeded delays after that. All three tests passed with the three-position overlap and stall checks still in place. [Cocotb bench](../tb/cocotb/test_rv32i_core.py) · [Pipeline verification record](pipeline_vivado_report.md#verification)

<a id="e-20-xsim-hit-three-setup-failures-before-the-directed-test-ran"></a>

**E-20. Three things went wrong before XSim could run the directed program.**

- Vivado rejected `launch_simulation` with `Common 17-53`. **Fix.** Save a project for each bench.
- XSim 2023.2 rejected the default `disable iff` with `XSIM 43-3980`. **Fix.** Put the clock and reset guard on each assertion.
- `$readmemh` couldn't open the directed HEX file and the core trapped at PC zero. **Fix.** Copy the image to the path the bench opens from XSim's working directory.

**Result.** The ALU, directed, and nine-trap benches all passed. [Tcl runner](../scripts/vivado_sim.tcl) · [Bound assertions](../tb/rv32i_core_assertions.sv) · [Pipeline verification record](pipeline_vivado_report.md#verification)

<a id="e-21-vivado-could-not-infer-block-ram-for-the-soc-memory"></a>

**E-21. Vivado wouldn't infer block RAM.** `Synth 8-3391` stopped the build. The SoC was reading and writing the RAM inside an asynchronously reset process, and Vivado couldn't map the 131,072-bit array as RAM or flatten it into bits.

**Fix.** Put the RAM reads and byte-lane writes in a clock-only process and kept ready/error in the resettable process. The Arty route used four RAMB36s. E-07 tracks the remaining warnings. [E-07](#e-07-vivado-drc-warnings-carried-over-to-the-nexys-build) · [SoC RTL](../rtl/rv32i_soc.sv) · [Routed implementation](pipeline_vivado_report.md#implementation)

<a id="e-22-the-pipeline-pull-request-conflicted-with-master"></a>

**E-22. The pipeline PR conflicted with master.** Both branches had changed the RTL, benches, scripts, and guides. Git hit add/add and content conflicts across them.

**Fix.** Kept the five-stage design and merged in master's verification and docs updates. The directed HDL tests and Python model passed, and PR #1 merged. [Resolution commit](https://github.com/kroix-ovo/rv32i-sv-core/commit/77f4956db0cd95a56ea1df392615acc135743d51) · [PR #1](https://github.com/kroix-ovo/rv32i-sv-core/pull/1)

## 2026-09-29 — Native SystemVerilog UVM and documentation

<a id="e-08-the-reset-test-failed-to-show-that-a-response-was-canceled"></a>

**E-08. The UVM reset test never saw an item get canceled.** `xsim_44956.backup.log` shows `RESET_ABORT` even though the next program restarted. The test reset as soon as it saw a request waiting for ready. At that point the driver might still be waiting for a sequencer item.

**Fix.** Forced a three-cycle fetch delay and waited for the driver to hold an item with valid high and ready low before asserting reset. The driver cancels the item before the old sequences stop. The bench now checks the cancel count and the restart. Seeds `1325` and `99` passed with zero UVM errors or fatals. [Scenario](../tb/uvm/rv32i_tests.svh) · [Driver](../tb/uvm/rv32i_uvm_pkg.sv) · [PR #3](https://github.com/kroix-ovo/rv32i-sv-core/pull/3)

<a id="e-09-a-load-use-dependency-could-be-mistaken-for-an-id-stall"></a>

**E-09. A load-use dependency didn't show up as an ID stall.** Fetch pauses while a load is in flight, so the next instruction can use the loaded value without entering ID early enough to stall there.

**Fix.** Counted dependencies and observed stalls separately. Seed `1325` had nine adjacent load-use dependencies and zero distinct load-use stall cycles. The model checked the dependent results. [UVM checks and verification record](uvm_verification.md#checks)

<a id="e-10-the-pdf-regeneration-command-outlived-its-script"></a>

**E-10. `make docs` points to a deleted script. (open)** The pipeline update removed `scripts/build_guide_pdfs.py`. The UVM merge kept that deletion, but the README and Makefile still reference it.

**Fix so far.** The checked-in PDFs are available. The regeneration command still needs a working builder. [Deletion commit](https://github.com/kroix-ovo/rv32i-sv-core/commit/6ec15e2e585b5eb1ea51f73ac6bc73c207260bc8) · [PR #2](https://github.com/kroix-ovo/rv32i-sv-core/pull/2) · [Makefile](../Makefile)

<a id="e-23-the-documentation-pass-edited-the-reference-paper"></a>

**E-23. Codex edited the wrong paper.** The Ascon DOCX and PDF were there as formatting references. Codex edited them during the RV32I docs pass, and I caught the mix-up.

**Fix.** Codex restored both Ascon files byte-for-byte, reverted the builder changes, and moved the temporary files out of that project. The RV32I paper went to a separate task. The exchange is in the September 29 Codex chat “Pipeline and verify RV32I CPU.”

## 2026-10-13 — FPGA bring-up

<a id="e-11-the-original-arty-wrapper-had-reset-polarity-backward"></a>

**E-11. The Arty reset was backward.** The first wrapper asserted reset when C2 was high. The red button pulls C2 low when pressed and leaves it high at rest.

**Fix.** Assert reset asynchronously on a low input and release it after two rising edges. XSim passed reset, the first software GPIO write, and restart. The physical reset check later passed on the Nexys with its own reset pin. [Board reset record](board_test_2026-10-13.md#reset-correction-and-simulation) · [Wrapper](../fpga/arty_a7_100t_top.sv)

<a id="e-12-jtag-accepted-an-arty-image-on-a-nexys"></a>

**E-12. The Arty image went onto a Nexys.** JTAG saw an `xc7a100t` and said programming succeeded twice. Neither LED blinked. Both boards use E3 for the clock, but Arty reset pin C2 is a microSD pin on Nexys, and the LED pins differ too.

**Fix.** Confirmed the board model and built the Nexys target with reset on C12 and LD0–LD3 on H17/K15/J13/N14. The software LED and heartbeat blinked and restarted after CPU RESET. [Board observations](board_test_2026-10-13.md#correct-nexys-target) · [Nexys constraints](../fpga/nexys_a7_100t.xdc) · [Programming receipts](evidence/2026-10-13/README.md)

<a id="e-13-a-vivado-batch-exit-could-hide-an-xsim-failure"></a>

**E-13. Vivado returned success after `$fatal`.** When XSim couldn't open the HEX file in E-20, the bench stopped with `$fatal` and the outer Vivado process still exited with zero.

**Fix.** `vivado_sim.tcl` now checks `simulate.log` for `PASS:` and fails the shell command if the log is missing or contains `Fatal:` or `ERROR:`. [E-20](#e-20-xsim-hit-three-setup-failures-before-the-directed-test-ran) · [Simulation runner](../scripts/vivado_sim.tcl)

<a id="e-14-the-led-demo-could-only-prove-a-smoke-test"></a>

**E-14. Blinking LEDs only proved the demo loop. (open)** The software blink showed the CPU could run a GPIO loop. The heartbeat showed the clock was running. There was no JTAG debug core to read retirement or the trap record.

**Fix so far.** Built a second Nexys image that runs the directed program and checks the full GPIO signature. The pass pattern for `0x600d600d` came back after all five resets. The bad-comparison and `EBREAK` cases passed in XSim. Physical fault injection and retirement tracing are still open. [Directed board test](board_test_2026-10-13.md#directed-rv32i-self-test) · [XSim fault and reset log](evidence/2026-10-13/raw/build/board/2026-10-13/selftest_sim.log)

<a id="e-25-the-pipeline-guide-fell-behind-the-verification-record"></a>

**E-25. The pipeline guide fell behind the tests. (open)** It still describes the cocotb setup and says physical execution is untested. Native UVM merged on September 29, and the Nexys passed on October 13.

**Fix so far.** The UVM and Nexys records have the results. The pipeline guide still needs links to both. The September Arty report covers its own run. [Pipeline guide](pipeline.md) · [UVM verification record](uvm_verification.md#verification-record) · [Nexys board test](board_test_2026-10-13.md)

## 2026-11-30 — Verification review

<a id="e-27-uvm-random-programs-never-generated-and"></a>

**E-27. The UVM random programs never generated `AND`. (open)** The instruction picker uses the bottom two bits of a linear congruential generator. Those bits cycle through four values. The `ADDI` case takes a second draw for its immediate and skips the `AND` choice. Replaying the generator for seeds `1325` and `99` gave 64 `ADDI`, 64 `XOR`, 64 `ADD`, and zero `AND` in the eight randomized blocks for each seed. The directed program does check `AND`. The responder uses the same low bits for its default 0–3-cycle delays, so each port runs through a repeating delay pattern.

**Fix so far.** The recorded random cases pass with the sequences they actually generated. The picker still needs a better random draw and a check that every intended operation appears in the random phase. [Program generator](../tb/uvm/rv32i_tests.svh) · [Memory responder](../tb/uvm/rv32i_uvm_pkg.sv) · [Directed program](../sim/build_programs.py)

<a id="e-28-the-scoreboard-cannot-see-every-register-write"></a>

**E-28. The scoreboard can't see every register write. (open)** The retirement port gives the test PC and instruction bits. The UVM model computes register values, while the scoreboard compares the DUT's retirement stream, memory traffic and signatures, and trap records. If a wrong register value never affects one of those observations, that case can pass. A matching load word on the bus also leaves the core's sign extension to be checked through what the program does with the loaded value.

**Fix so far.** The directed program explicitly checks results, including signed loads. Full per-retirement comparison would need visibility into the actual destination register and write data. [Core retirement ports](../rtl/rv32i_core.sv) · [UVM scoreboard](../tb/uvm/rv32i_scoreboard.svh) · [Directed program](../sim/build_programs.py)

**E-29. CI was missing two Verilator build tools.** The Icarus benches passed. Verilator 5.048 generated the cocotb makefile, which tried to compile with `ccache g++`. The runner didn't have `ccache`, so make stopped with error 127. After adding it, compilation finished and linking failed with `cannot find 'ld'` because the makefile asked for `-fuse-ld=mold`.

**Fix.** Install `ccache` and `mold` alongside Icarus in the RTL workflow. [Compiler failure](https://github.com/kroix-ovo/rv32i-sv-core/actions/runs/46466356140) · [Linker failure](https://github.com/kroix-ovo/rv32i-sv-core/actions/runs/46466641783) · [RTL workflow](../.github/workflows/rtl.yml)
