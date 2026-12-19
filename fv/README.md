<!--
Copyright (c) 2026 S. B. Mahafuj Bondhon
SPDX-License-Identifier: Apache-2.0 WITH SHL-2.1
-->
# CV32E20 formal checks (`fv/`)

SymbiYosys checks of the CV32E20 configuration of `cve2`, written as SystemVerilog checker
modules that `bind` to the unmodified RTL. They encode the CV32E20 spec rulings:

- **M-mode and Debug-mode only (no U-mode).** `misa.U == 0`; `mstatus.TW == 0`, `mstatus.MPRV == 0`,
  `mstatus.MPP == M`; `dcsr.prv == M`; the ID and LSU privilege levels are always M.
- **No PMP.** `pmpcfg0..3`, `pmpaddr0..15`, `mseccfg` and `mseccfgh` are unimplemented and every
  access traps (`illegal_csr_insn_o`).
- **No `menvcfg`/`menvcfgh` or `mcounteren`** (they do not exist without U-mode). Every access traps.
- **`misa` reads `0x4000_1104`** (RV32 I, M, C; no B, no U).
- **No bit-manipulation (`RV32B = RV32BNone`).** Every Zba, Zbb and Zbs encoding decodes as illegal,
  for every register and shift-amount field. RV32I `add` still decodes as legal. The checker
  also asserts `RV32B == RV32BNone` (`P_dec_rv32b_none`), so binding it to a decoder built with
  bit-manipulation fails instead of silently skipping these checks.

## Layout

| File | Role |
|---|---|
| `sv/fv_cve2_decoder_assert.sv` | Checker for `cve2_decoder` (`P_dec_*` asserts, `C_dec_*` covers) |
| `sv/fv_cve2_cs_registers_assert.sv` | Checker for `cve2_cs_registers` (`P_csr_*`, `C_csr_*`) |
| `sv/fv_binds.sv` | `bind` statements attaching both checkers to every instance of their module |
| `sv/fv_cve2_top_harness.sv` | Full core: `cve2_top` with the parameters of `tb/core/cv32e20_tb_wrapper.sv` |
| `sv/fv_decoder_harness.sv`, `sv/fv_cs_registers_harness.sv` | Unit harnesses: one module, all inputs free |
| `sv/fv_cve2_clock_gate.sv` | Formal model of `cve2_clock_gate` (see [Limits](#limits)) |
| `fv_*.sby` | One SymbiYosys file per harness (tasks `bmc`, `prove`, `cover`; `fv_cve2_top`: `bmc`, `cover`) |
| `scripts/mutate_check.sh` | Non-vacuity check: RTL mutants must fail, controls must pass |
| `scripts/sv2v_expand_binds.py` | Applies `fv_binds.sv` for the sv2v frontend, which cannot parse `bind` |

The same checkers run in all three harnesses. A failure in the full core and one in a unit
harness point at the same `P_*` label.

## Prerequisites

- [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build) release `2026-12-07` (see
  [Manual reproducibility](#manual-reproducibility)). It provides `yosys` with `read_slang`,
  `sby`, `yices` and `z3`.
- `git`, GNU `make`, `bash`. Also `python3` and `sv2v`, for `FRONTEND=sv2v` and the mutation check.
- No OSS CAD Suite? Use [YoWASP](https://yowasp.org) (`pip install yowasp-yosys`, plus `sby` and
  `z3`) with `make YOWASP=1`. This was tested with YoWASP Yosys 0.71.

The core RTL comes from the same place the simulation flow gets it. `make` clones
`CV_CORE_REPO`/`CV_CORE_BRANCH`/`CV_CORE_HASH` from `sim/ExternalRepos.mk` into
`core-v-cores/cv32e20` if that directory is missing, and stops if an existing checkout there is
not at `CV_CORE_HASH` (it never changes a checkout itself). `CV_CORE_PATH=<absolute dir>` uses
an existing `cve2` checkout as is instead, read in place and never modified.

## Manual reproducibility

All results in this README were produced with OSS CAD Suite release **`2026-12-07`**, whose
`yosys -V` reports `Yosys 0.71+211 (git sha1 bc7e35f27, ...)`. The release bundles yosys-slang
(`read_slang`), SymbiYosys, Yices 2 and Z3. Use this release to reproduce the results; others
may work, but runtimes and solver behaviour can differ. The flow has been run on Linux x86-64
and macOS (Apple silicon).

1. Download the archive for your platform from the
   [`2026-12-07` release](https://github.com/YosysHQ/oss-cad-suite-build/releases/tag/2026-12-07)
   and check its SHA-256:

   | Platform | Archive | SHA-256 |
   |---|---|---|
   | Linux x86-64 | `oss-cad-suite-linux-x64-20261207.tgz` | `b47ef87aa6f678bb6e193ef53b337d94eb62da2da2caa6ffb87e6f5418e41172` |
   | Linux arm64 | `oss-cad-suite-linux-arm64-20261207.tgz` | `a342824a8b3b26fa52d252ad00c43b73444fdec261ea8b28e8612a132c493c0f` |
   | macOS arm64 | `oss-cad-suite-darwin-arm64-20261207.tgz` | `65ecf5e57c224fef19344c08512e3ad8cd5fa57953f9f44c8d648999e0deb437` |
   | macOS x86-64 | `oss-cad-suite-darwin-x64-20261207.tgz` | `c2ee84590876777c790341810080e598eae7d6a7b2b48782fd9d1793614e7452` |

   ```sh
   f=oss-cad-suite-linux-x64-20261207.tgz     # the archive for your platform, from the table
   curl -fLO https://github.com/YosysHQ/oss-cad-suite-build/releases/download/2026-12-07/$f
   shasum -a 256 $f                           # must match the table
   tar -xzf $f
   export PATH="$PWD/oss-cad-suite/bin:$PATH"
   yosys -V                                   # Yosys 0.71+211 (git sha1 bc7e35f27, ...)
   ```

   On macOS, download with `curl` as shown. An archive downloaded with a browser is
   quarantined, and macOS blocks its tools unless you first run
   `xattr -d com.apple.quarantine $f`.

2. From the top of the `cv32e20-dv` checkout, run every job:

   ```sh
   cd fv
   make all
   ```

   `make all` clones the core pinned in `sim/ExternalRepos.mk` (`094e974`) into
   `core-v-cores/cv32e20` if it is not there yet, runs the eight jobs and prints a summary. Every
   job must report `PASS` and `make` must exit with status 0. The jobs take about 20 s on an
   Apple M2, plus the one-time clone of the core.

3. Optional cross-checks: `make all FRONTEND=sv2v` (needs `sv2v` 0.0.13) must also pass all
   eight jobs, and `scripts/mutate_check.sh` must report both controls `PASS` and all 18
   mutants killed (see [Mutation check](#mutation-check)).

## Running

```sh
make -C fv                          # all jobs: read_slang, smtbmc yices; prints a summary
make -C fv FRONTEND=sv2v            # same jobs through sv2v + read_verilog -formal
make -C fv SOLVER=z3                # another smtbmc solver (much slower here, see below)
make -C fv YOWASP=1                 # YoWASP yosys/smtbmc (defaults to SOLVER=z3)
make -C fv CV_CORE_PATH=$PWD/../cve2   # an existing cve2 checkout (absolute path)
make -C fv fv_cve2_top_bmc          # a single job: <harness>_<task>
make -C fv JOBS="fv_decoder_prove fv_cs_registers_prove"
make -C fv info                     # which core checkout is used vs. the pin
fv/scripts/mutate_check.sh          # non-vacuity check (same FRONTEND/YOWASP/CV_CORE_PATH env)
make -C fv clean
```

Each job writes `fv/build/<job>.log` and the sby directory `fv/build/<job>/`. A counterexample
trace is in `fv/build/<job>/engine_0/trace.vcd`. `make` runs every job, prints the summary and
exits non-zero unless every job passes; a single job target exits non-zero when that job fails.

## What is proven

| Job | Harness | Engine | Result |
|---|---|---|---|
| `fv_decoder_bmc` / `_prove` / `_cover` | `cve2_decoder`, every 32-bit instruction word | BMC depth 20, k-induction, cover | **Unbounded proof**; 8/8 covers reached |
| `fv_cs_registers_bmc` / `_prove` / `_cover` | `cve2_cs_registers`, any CSR access, trap, MRET/DRET, NMI, debug entry | BMC depth 20, k-induction, cover | **Unbounded proof**; 14/14 covers reached |
| `fv_cve2_top_bmc` | full `cve2_top`, free buses, interrupts, NMI, debug request | BMC depth 20 | **Bounded**: holds for the first 20 cycles after reset |
| `fv_cve2_top_cover` | same | cover, depth 20 | 22/22 covers reached by the real core, all by cycle 8 |

The full-core covers show that the core itself, fetching arbitrary instructions, reaches every
checked scenario: illegal Zba/Zbb/Zbs decode, each PMP/`mseccfg`/`menvcfg`/`mcounteren` trap,
`csrw mstatus` and `csrw dcsr` trying to set U-mode, MRET (normal and from an NMI), DRET, trap
entry and debug entry. The checkers are therefore not vacuous inside the core.

The unit harnesses close the unbounded proof (k-induction) because the bind also exposes
internal state (`priv_lvl_q`, `mstatus_q.{tw,mprv,mpp}`, `mstack_q.mpp`, `dcsr_q.prv`). These are
asserted directly, which makes them inductive. Checking `mstatus`/`dcsr` only through CSR reads
leaves k-induction UNKNOWN.

Measured on an Apple M2, core at the pinned `094e974`. The yices columns use OSS CAD Suite
2026-12-07 (darwin-arm64); the z3 column uses YoWASP Yosys 0.71 (`make YOWASP=1`):

| Job | slang + yices | sv2v + yices | slang + z3 (YoWASP) |
|---|---|---|---|
| `fv_decoder_bmc` / `_prove` / `_cover` | 0 / 1 / 0 s | 1 / 1 / 0 s | 4 / 4 / 3 s |
| `fv_cs_registers_bmc` / `_prove` / `_cover` | 2 / 1 / 2 s | 1 / 2 / 2 s | 204 / 358 / 6 s |
| `fv_cve2_top_bmc` (depth 20) | 4 s | 5 s | 561 s |
| `fv_cve2_top_cover` (depth 20) | 8 s | 13 s | 27 s |
| **`make -C fv`, wall clock** | **19 s** | **28 s** | **19.5 min** |

yices is the default because z3 is about 60× slower on these models (the 64-bit
`mcycle`/`minstret` and 40-bit HPM counters are in the cone of the CSR checks). Every job also
passes with z3; it just takes ~20 minutes instead of ~20 seconds.

## Mutation check

`scripts/mutate_check.sh` copies `rtl/` and `fv/` to a fresh temporary directory, so the real
checkout is only read. It applies 18 single-edit mutants to guarded RTL conditions in
`cve2_decoder.sv` and `cve2_cs_registers.sv`, then runs the matching unit-harness BMC (depth 6).
Every mutant must FAIL on one of the properties that guard it, and the unmutated controls must
PASS. Mutations are matched by exact text, not line numbers, so they survive core updates. If a
text no longer matches, the script reports it.

Result at `094e974` for both frontends: **2/2 controls PASS, 18/18 mutants killed** (about 20 s).
Each mutant enables one of the following: Zba/Zbb/Zbs decode, an illegal `add`, `UmodeEnabled`,
`misa.B`, writable `mstatus.TW`/`MPRV`, MRET to U, `mstack.mpp = U`, `dcsr.prv = U`, DRET to U, a
missing `pmpcfg3`/`pmpaddr15` trap, or legal `mseccfgh`/`menvcfg`/`mcounteren`.

## Limits

- **Bounded vs. unbounded.** The unit-harness results are unbounded proofs. The full-core result
  is BMC to depth 20, so it covers the first 20 cycles after reset. The covers show that this
  depth already includes every checked scenario.
- **`SYNTHESIS` is defined.** `read_slang` predefines it, and the Makefile passes `-DSYNTHESIS` to
  sv2v. `prim_assert.sv` therefore uses its dummy macros, and the RTL's own embedded
  `ASSERT`s are *not* checked here. Only the `fv/` checkers are.
- **Immediate assertions only.** The checkers use immediate `assert`/`cover` in `always_comb`:
  each one is a predicate on the current state and inputs, checked at every step. There are no
  concurrent (temporal) SVA properties such as `|=>` or `##N`. Support for these differs between
  `read_slang` and `read_verilog -formal`. If you need a temporal property, keep explicit history
  in the checker (a registered copy of the signal) so it works with both frontends.
- **Clock gate.** `rtl/cve2_clock_gate.sv` (a latch-based gate) is replaced by
  `sv/fv_cve2_clock_gate.sv`, which always passes the clock. smtbmc only accepts a derived clock
  through `clk2fflogic`, which doubles the unrolling depth. Gating only stalls the core, so every
  state the real core can reach is still reachable and the state assertions remain sound.
- **Environment.** In the full core, configuration straps (`boot_addr`, `hart_id`, debug
  addresses, `test_en=0`) match the TB wrapper and every other input is free. That includes
  `irq_nm_i`, `instr_err_i` and `data_err_i`, which the TB ties to 0, so the environment is a
  superset of the TB's. The CS-register harness assumes reset in cycle 0 and the RTL's interface
  contract `csr_op_en_i -> csr_access_i`. Undriven values are free (sby runs
  `setundef -undriven -anyseq`), which is conservative for asserts.
- **`proc -norom` + `memory_map`.** A `case` table lowered to a ROM keeps its INIT only at step 0,
  so k-induction would treat its contents as free state. These two passes prevent that.

## Extending

1. **New property on an existing module:** add a labelled `P_<area>_<name>: assert (...)` and a
   matching `C_...: cover (...)` to its checker. If it needs an internal RTL signal, add an input
   to the checker and connect it by name in `sv/fv_binds.sv`. No RTL change is needed.
2. **New module:** write `sv/fv_<module>_assert.sv` and add a `bind <module> ...` to
   `sv/fv_binds.sv`. It is then also checked inside `fv_cve2_top_harness`, with no further
   change. For a deeper or unbounded proof, add `sv/fv_<x>_harness.sv` plus `fv_<x>.sby`, then
   add `fv_<x>` to `HARNESSES` and its tasks to `TASKS_fv_<x>` in the `Makefile`.
3. **Keep it honest:** add a mutant to `scripts/mutate_check.sh` that breaks the guarded RTL
   condition, and check that it is killed by the new property.
