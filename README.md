# Embedded C TDD Kit (Host & AVR)

Copyright (c) 2026 AP24110010769 <banavathuramkumar@gmail.com> - MIT License

A multi-platform Embedded C99 Test-Driven Development (TDD) starter project supporting:

1. **Host machine** (Windows, Linux, macOS) for fast local development and unit testing.
2. **Embedded hardware** (AVR ATmega2560) with QEMU simulation and hardware flashing.

## Key Technologies

- **[Unity](https://github.com/ThrowTheSwitch/Unity)**: Lightweight C unit testing framework (`unity`, `unity_fixture`, `unity_memory`, `unity_bdd`).
- **[Zig](https://ziglang.org/)**: Portable build system (`build.zig`), host C compiler (`zig cc`), and automated Unity test runner generator (`dep/unity_testrunner.zig`), avoiding Ruby/CMake/Make dependencies.
- **AVR Toolchain**: `avr-gcc` for cross-compilation, `qemu-system-avr` for simulation, and `avrdude` for flashing.

## Project Structure

```text
├── build.zig                 # Zig build configuration & custom ./build tool
├── dep/
│   ├── nomake.zig            # Portable build helper in Zig
│   ├── unity_testrunner.zig  # Automatic Unity test runner generator
│   ├── port/avr/             # AVR ATmega2560 hardware abstraction
│   └── unity/                # Unity test framework
├── include/
│   └── add.h                 # Public header example
├── src/
│   ├── add.c                 # Production module example
│   └── prodmain.c            # Production entry point
└── test/
    ├── testmain.c            # Test entry point
    ├── test_add.c            # Unit tests for add()
    └── runner/               # Auto-generated Unity test runners
```

## Adding Files

In `build.zig`, source files are organized into four lists:

- `production_lib_files`: Production code linked to both the production executable and tests.
- `test_lib_files`: Test files from which Unity test runners are automatically generated.
- `production_exe_files`: Production entry-point files (not linked to tests).
- `test_exe_files`: Test entry-point files.

Add any extra header directories to `include_dirs` in `build.zig`.

## Building and Running

### Option 1: Using Zig (Recommended, v0.13.0)

Build and run unit tests on the host (test runners are generated automatically):

```sh
zig build test
```

Build and run the production binary on the host:

```sh
zig build run -- 1 2
```

Build the standalone `./build` tool for embedded targets:

```sh
zig build-exe build.zig
./build -h
```

Simulate tests or production firmware on AVR ATmega2560 using QEMU (`Ctrl+A` then `X` to quit):

```sh
./build test_run
./build prod_run
```

Flash to AVR ATmega2560 hardware:

```sh
./build test_flash SERIAL=/dev/ttyACM0
./build prod_flash SERIAL=/dev/ttyACM0
```

### Option 2: Using GCC directly on Host

If Zig is not installed, you can compile and run directly with `gcc`:

```sh
mkdir -p out/gcc
gcc -std=c99 -pedantic -Wall -Wextra -Wundef -Werror \
  -I./include -I./dep/unity/src -I./dep/unity/extras/fixture/src \
  -I./dep/unity/extras/memory/src -I./dep/unity/extras/bdd/src \
  src/add.c test/testmain.c test/test_add.c \
  test/runner/testrunner.c test/runner/test_add_runner.c \
  dep/unity/src/unity.c dep/unity/extras/fixture/src/unity_fixture.c \
  dep/unity/extras/memory/src/unity_memory.c \
  -o out/gcc/test

./out/gcc/test -v
```
