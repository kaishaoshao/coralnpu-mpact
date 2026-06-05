# CoralNPU Instruction Simulator

This project contains the instruction simulator of CoralNPU ML core based on
[MPACT-Sim](https://github.com/google/mpact-sim) and
[MPACT-RiscV](https://github.com/google/mpact-riscv). The simulator supports
RISC-V 32im configuration + CoralNPU-specific SIMD instructions. Please review
[ISA Spec](https://opensecura.googlesource.com/sw/kelvin/+/master/docs/kelvin_isa.md)
for more detail

## Project structure

```
sim         Simulator implementations
  |
  ˪ proto   Trace dump protobuf definition.
  |
  ˪ renode  Renode(https://github.com/renode/renode) integration interface
  |
  ˪ test    Simulated instruction / Framework function unit tests
```

## Build simulator

To build all targets, run

```bash
bazel build //...
```

Specifically, the simulator standalone binary can be built with

```bash
bazel build //sim:coralnpu_sim
```

## Run programs on the simulator

The simulator runs a compiled RISC-V ELF. This repository ships a few sample
ELFs under `sim/test/testfiles/` that are useful to verify your environment.

### Simulator binaries

- `//sim:coralnpu_sim`
  Legacy CoralNPU CLI. Supports ARM semihosting via `--use_semihost`.
- `//sim:coralnpu_m3_sim`
  CoralNPU M3 CLI.
- `//sim:coralnpu_v2_sim`
  CoralNPU V2 CLI.

Build them with:

```bash
bazel build //sim:coralnpu_sim //sim:coralnpu_m3_sim //sim:coralnpu_v2_sim
```

### Quick start

Run an ELF that exits via `mpause`:

```bash
bazel run //sim:coralnpu_m3_sim -- \
  "$PWD/sim/test/testfiles/hello_world_mpause.elf"
```

Run an ELF that uses ARM semihosting:

```bash
bazel run //sim:coralnpu_sim -- \
  --use_semihost \
  --max_physical_address=0x3ffffffff \
  "$PWD/sim/test/testfiles/hello_world_rv32imf.elf"
```

The `hello_world_rv32imf.elf` sample needs a larger visible address space than
the default 4 MB configuration, so `--max_physical_address=0x3ffffffff` is
required for that test case.

Run an ELF that uses HTIF semihosting:

```bash
bazel run //sim:coralnpu_m3_sim -- \
  --semihost_htif \
  "$PWD/sim/test/testfiles/coralnpu_v2_rvv_add_intrinsic.elf"
```

### Running your own program

1. Compile your program into a RISC-V ELF.
2. Choose the simulator binary that matches your target architecture.
3. Run it with the ELF path.

Example:

```bash
bazel run //sim:coralnpu_m3_sim -- /abs/path/to/program.elf
```

If your ELF is linked at higher addresses, add memory configuration flags that
match your program layout:

```bash
bazel run //sim:coralnpu_m3_sim -- \
  --allow_memory_region=0x0:0x2000:rx \
  --allow_memory_region=0x10000:0x8000:rw \
  --allow_memory_region=0x20000000:0x400000:rw \
  /abs/path/to/program.elf
```

### Useful flags

For `coralnpu_sim`:

- `--use_semihost`: enable ARM semihosting.
- `--entry_point=0x...`: override the ELF entry point.
- `--max_physical_address=0x...`: increase the visible physical address range.
- `--interactive`: start the interactive debug shell.

For `coralnpu_m3_sim` and `coralnpu_v2_sim`:

- `--entry_point=0x...`: override the ELF entry point.
- `--exit_on_ebreak`: stop when the program executes `ebreak`.
- `--semihost_htif`: enable HTIF semihosting.
- `--allow_memory_region=start:length:rwx`: allow program access to a memory
  region.
- `--interactive`: start the interactive debug shell.

### Common failure modes

- `Unable to open elf file`
  Use an absolute path such as `"$PWD/..."`.

- `Memory store access fault`
  The program accessed memory outside the configured range. Increase
  `--max_physical_address` for `coralnpu_sim`, or add/adjust
  `--allow_memory_region` for `coralnpu_m3_sim` / `coralnpu_v2_sim`.

- The simulator prints `Starting simulation` and never exits
  The ELF did not trigger a halt condition recognized by that CLI. Use a sample
  that exits via `mpause`, or enable the matching semihosting mode.

## Sample ELF guide

The ELF files under `sim/test/testfiles/` are not all the same kind of test.
Some are plain RISC-V bring-up programs, while others exercise CoralNPU custom
instructions.

### Plain RISC-V programs

- `hello_world_rv32imf.elf`
  Basic RISC-V hello-world style program. Uses ARM semihosting. Good for
  validating ELF loading, semihosting, and scalar execution. This does not
  demonstrate CoralNPU custom instructions.
- `hello_world_mpause.elf`
  Basic program that exits via `mpause`. Good for validating that the simulator
  can run and stop cleanly without semihosting.
- `rv32i.elf`
  Scalar RISC-V RV32I sample. Used to validate base integer instruction
  execution and semihost output.
- `rv32m.elf`
  Scalar RISC-V RV32M sample. Used to validate multiply/divide instructions and
  semihost output.
- `rv32soft_fp.elf`
  Scalar RISC-V sample that exercises software floating-point behavior.
- `rv32uf_fadd.elf`
  Negative test. Used to confirm unsupported floating-point instructions trap
  as illegal instructions.
- `coralnpu_ebreak.elf`
  Control-flow / halt behavior sample. Used to verify `ebreak` handling.

### CoralNPU / extension programs

- `coralnpu_vldvst.elf`
  CoralNPU vector load/store test. This is a real CoralNPU-oriented sample and
  is the simplest shipped example that clearly exercises custom vector/NPU data
  movement behavior.
- `coralnpu_perf_counters.elf`
  CoralNPU performance-counter related sample. Used to verify custom counter
  behavior and successful completion of a CoralNPU-oriented program.
- `coralnpu_v2_rvv_add_intrinsic.elf`
  CoralNPU V2/M3 sample used heavily by `CoralNPUSimulator` tests. It exercises
  vector execution and memory effects, and the tests verify the computed output
  array and breakpoint behavior. This is the best sample if you want to verify
  something closer to "NPU program execution" instead of plain scalar RISC-V.

### Which sample should I run?

- If you want to verify the simulator basically works:
  run `hello_world_mpause.elf` or `hello_world_rv32imf.elf`.
- If you want to verify semihosting:
  run `hello_world_rv32imf.elf` with `//sim:coralnpu_sim -- --use_semihost`.
- If you want to verify CoralNPU vector/custom instruction execution:
  run `coralnpu_vldvst.elf` or `coralnpu_v2_rvv_add_intrinsic.elf`.
- If you want to verify breakpoint / halt behavior:
  run `coralnpu_ebreak.elf` or use `coralnpu_v2_rvv_add_intrinsic.elf` in the
  interactive/debug-oriented simulator flow.

### Recommended commands

Basic simulator sanity check:

```bash
bazel run //sim:coralnpu_m3_sim -- \
  "$PWD/sim/test/testfiles/hello_world_mpause.elf"
```

Plain RISC-V semihost sample:

```bash
bazel run //sim:coralnpu_sim -- \
  --use_semihost \
  --max_physical_address=0x3ffffffff \
  "$PWD/sim/test/testfiles/hello_world_rv32imf.elf"
```

CoralNPU vector/custom instruction sample:

```bash
bazel run //sim:coralnpu_m3_sim -- \
  "$PWD/sim/test/testfiles/coralnpu_vldvst.elf"
```

CoralNPU V2/M3 vector sample with HTIF semihosting:

```bash
bazel run //sim:coralnpu_m3_sim -- \
  --semihost_htif \
  "$PWD/sim/test/testfiles/coralnpu_v2_rvv_add_intrinsic.elf"
```

### ELF to simulator mapping

Use the following matrix instead of guessing which CLI matches which sample:

| ELF | Recommended simulator | Extra flags | What it validates |
| --- | --- | --- | --- |
| `hello_world_mpause.elf` | `//sim:coralnpu_m3_sim` | none | Basic simulator execution and clean stop via `mpause`. |
| `hello_world_rv32imf.elf` | `//sim:coralnpu_sim` | `--use_semihost --max_physical_address=0x3ffffffff` | Plain RISC-V semihosting and larger userspace memory layout. Not a CoralNPU-specific workload. |
| `rv32i.elf` | `//sim:coralnpu_sim` | `--use_semihost --max_physical_address=0x3ffffffff` | Plain RV32I execution. |
| `rv32m.elf` | `//sim:coralnpu_sim` | `--use_semihost --max_physical_address=0x3ffffffff` | Plain RV32M execution. |
| `rv32soft_fp.elf` | `//sim:coralnpu_sim` | `--use_semihost --max_physical_address=0x3ffffffff` | Software floating-point behavior. |
| `rv32uf_fadd.elf` | `//sim:coralnpu_sim` | none | Illegal-instruction / unsupported floating-point negative test. |
| `coralnpu_ebreak.elf` | `//sim:coralnpu_sim` | none | `ebreak` halt behavior. |
| `coralnpu_vldvst.elf` | `//sim:coralnpu_sim` | none | CoralNPU vector load/store path. Expected output includes `vld_vst test passed!`. |
| `coralnpu_perf_counters.elf` | `//sim:coralnpu_sim` | none | CoralNPU performance counter behavior. |
| `coralnpu_v2_rvv_add_intrinsic.elf` | `//sim:coralnpu_m3_sim` or `//sim:coralnpu_v2_sim` | `--semihost_htif` recommended | Vector execution and output-memory verification in the newer `CoralNPUSimulator` flow. |

### Important distinctions

- `coralnpu_sim` and `coralnpu_m3_sim` / `coralnpu_v2_sim` are not interchangeable for every sample.
- `hello_world_rv32imf.elf` is a plain RISC-V semihost sample. It is useful for bring-up, but it does not prove CoralNPU custom instruction execution.
- `coralnpu_v2_rvv_add_intrinsic.elf` contains vector instructions such as `vsetvli`, `vle8.v`, `vwadd.vv`, and `vse16.v`, so it is a better sample for validating non-scalar execution.
- `coralnpu_vldvst.elf` is a CoralNPU vector sample, but it is not an HTIF semihost sample. Do not assume `--semihost_htif` is required or helpful for it.

### How to tell whether an ELF is really using extensions

Check one or more of the following:

1. Disassemble the ELF and look for vector/custom instructions:

```bash
/home/shaokai/Terapines/ZCC/4.1.9/bin/llvm-objdump -d /abs/path/to/program.elf
```

2. Look for mnemonics such as:
   `vsetvli`, `vle*`, `vse*`, `vwadd*`

3. Watch for `.insn` or `<unknown>` in the disassembly.
   This often means the disassembler does not know a custom encoding even if the
   simulator's decoder does.

4. Cross-check the corresponding tests under `sim/test/` to see whether the ELF
   is validated through:
   output buffers, vector registers, custom halt instructions, or custom CSRs.

### Known good examples

To verify plain RISC-V semihosting:

```bash
bazel run //sim:coralnpu_sim -- \
  --use_semihost \
  --max_physical_address=0x3ffffffff \
  "$PWD/sim/test/testfiles/hello_world_rv32imf.elf"
```

To verify CoralNPU vector load/store behavior:

```bash
bazel run //sim:coralnpu_sim -- \
  "$PWD/sim/test/testfiles/coralnpu_vldvst.elf"
```

To verify vector execution in the newer simulator flow:

```bash
bazel run //sim:coralnpu_m3_sim -- \
  --semihost_htif \
  "$PWD/sim/test/testfiles/coralnpu_v2_rvv_add_intrinsic.elf"
```
