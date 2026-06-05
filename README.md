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
