# Changelog

## [Unreleased]

### Changed

- The macOS headers embedded for `-target=*-darwin` are now only those Apple
  publishes under an open license. The C library, pthreads, sockets, Mach,
  CommonCrypto and curses headers stay; `simd/`, `xpc/`, `rpcsvc/`,
  `compression.h`, `launch.h`, `sandbox.h`, `removefile.h` and a few others are
  gone.

### Fixed

- Compiling for Linux, `-lm`, `-lpthread`, `-ldl`, `-lrt` and `-pthread` now
  work; they failed with `library 'm' not found`. musl keeps all of these in
  `libc.a`, but the build systems that pass them expect the libraries to exist.
- `<sys/queue.h>`, `<sys/cdefs.h>` and `<sys/tree.h>` are available for Linux
  targets, as with musl on a distribution.
- `-bt` and `-ftest-coverage` work, for every target, and `-b` for Windows and
  macOS output. They failed with `library '<target>-bt-exe.o' not found` (or
  an undefined `__store_test_coverage`).
- Programs compiled for aarch64 macOS run on Apple Silicon whatever machine
  tcc ran on: tcc now signs them itself, the way Apple's linker does. Before,
  only output compiled on a Mac was signed, by running Apple's `codesign`, and
  Apple Silicon refuses to run unsigned programs.
- Output for the target tcc itself runs on no longer depends on where the tcc
  binary was built. On macOS, that target's output used DWARF debug info and a
  `-bt` backtrace named only the innermost frame.

## [0.9.27-unstable-2025-01-06-2] - 2026-09-26

### Changed

- The Windows binary is now built by the same compiler as the Linux and macOS
  ones. It is about 8% smaller (12.1 MB to 11.1 MB). Checked on Windows 10
  against the previous binary: `-version`, compiling and running a program for
  Windows, and cross-compiling one for Linux, which comes out byte-identical.

  It now uses the Universal C Runtime, which is part of Windows 10 and later.
  On Windows 7 or 8.1 that runtime has to be installed first — it comes through
  Windows Update. The previous binary did not need it.

### Fixed

- A bare `tcc` compiles for the machine it runs on. It always compiled for
  x86_64 Linux instead, whatever the machine — so on Windows `tcc hello.c -o
  hello.exe` produced a Linux binary Windows refused to start, and on an ARM or
  macOS machine it produced an x86_64 Linux one. Naming the target explicitly
  (`-target=…`) always worked and still does.
- `tcc -run` works. It failed with `library 'x86_64-runmain.o' not found` on
  every release so far — the object `-run` needs was never built, because
  upstream builds it only for a compiler that targets its own machine, and
  every target here is cross-built. With it in place, running a C file straight
  from source works, `#!/path/to/tcc -run` shebang scripts included.
