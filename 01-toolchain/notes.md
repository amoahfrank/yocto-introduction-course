# HW01 – Cross-compiled C application and shared library

## Scope

`hello` is an AArch64 (ARM64) Linux program whose `main()` calls `print_message()` from its own shared library, `libmessage.so`. Both were built and checked on my x86_64 PC. What follows is limited to what I observed there with `make`, `file` and `readelf`.

## Toolchain and host

- Host: x86_64 PC, Windows 11, WSL 2 with Ubuntu 24.04 LTS. GNU Make 4.3 and file 5.45 were already installed.
- Cross toolchain: Bootlin `aarch64--glibc--stable-2024.05-1` (the lecture's), with GCC 13.3.0, binutils 2.41 and glibc 2.39.
- I copied the archive from my Windows drive into WSL, checked it against Bootlin's published SHA-256 (`sha256sum -c` printed `OK`) and unpacked it in `~/toolchains`.
- Tool prefix: `CROSS_COMPILE=aarch64-linux-`.

## Build command

```bash
export PATH="$HOME/toolchains/aarch64--glibc--stable-2024.05-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
cd 01-toolchain/hello-shared
make clean
make
```

`hello-shared/build.log` is the unedited output of the recipe in `task.md` and ends with `Build exit status: 0`. `commands.txt` repeats these steps, plus the toolchain download and checksum, for a fresh machine; run from the repository root, it finished with exit status 0.

## How the Makefile models the build

- `message.o` is built from `message.c` and `message.h` with `-fPIC`.
- `libmessage.so` is linked from `message.o` with `-shared -Wl,-soname,libmessage.so`.
- `main.o` is built from `main.c` and `message.h`.
- `hello` is linked from `main.o` against the library by name, `-L. -lmessage`; `message.c` and `message.o` are never part of it.
- `CC` is `$(CROSS_COMPILE)gcc`. If no prefix is given, the Makefile falls back to `aarch64-linux-gnu-`, never the host `gcc` (`env -u CROSS_COMPILE make -n -B` showed `aarch64-linux-gnu-gcc`).
- `make clean` removes `hello`, `libmessage.so`, `main.o` and `message.o`.

I tested the dependencies instead of assuming them. After touching `message.h`, both objects were rebuilt. After touching `message.c`, only the library was rebuilt and `hello` relinked. After touching `main.c`, only `main.o` was rebuilt and `hello` relinked.

## Position-independent code (question 1)

The option is `-fPIC`. A shared library has no fixed load address: the loader places it wherever there is room, possibly at a different address in each process. PIC code does not depend on that address. It reaches its own code relative to the current instruction, and reaches symbols that may live in another file (such as `puts` in libc) through the GOT and PLT tables, which the loader fills in at run time. The code pages therefore never need patching, so they stay read-only and one copy can be shared by every program that uses the library.

I checked the mechanism on a small test library with one global variable. Built with `-fPIC`, the variable is reached through a run-time relocation (`R_AARCH64_GLOB_DAT ... counter`); built with `-fno-pic`, there is no such entry, so the reference is fixed at link time. This toolchain compiles in PIE mode by default (`__PIE__ 2`), which assumes every symbol stays inside one executable, so I set `-fPIC` explicitly for the library object instead of relying on a default.

## Why compiling here does not mean it runs here (question 2)

A successful build only shows that the code is valid and that the linker found every symbol in the toolchain's AArch64 libraries. It says nothing about the processor that will run the result. `file` reports `ARM aarch64` for both files, while my PC's CPU is x86_64, so the kernel refuses to start the program: `./hello` gave `cannot execute binary file: Exec format error` (exit status 126). The program would also need the AArch64 loader `/lib/ld-linux-aarch64.so.1` and an AArch64 `libc.so.6`, which my PC does not have.

## Dynamic linkage

All checks use the cross toolchain's `aarch64-linux-readelf`. The full output is in `readelf-output.txt`, and the architecture check is in `file-output.txt`.

- Dependency: `readelf -d hello` shows `(NEEDED) Shared library: [libmessage.so]`. That name is the library's SONAME, which `readelf -d libmessage.so` shows as `Library soname: [libmessage.so]`.
- `print_message`: undefined in `hello` (`FUNC GLOBAL DEFAULT UND print_message`) and defined in `libmessage.so` (value `0x5d0`, size 12, section 11, which is `.text`).
- Output routine: `message.c` calls `puts`. The library lists `UND puts@GLIBC_2.17` and `NEEDED [libc.so.6]`, so glibc's `libc.so.6` supplies it at run time.
- Run-time lookup: `readelf -l hello` names the interpreter `/lib/ld-linux-aarch64.so.1`. This loader searches `LD_LIBRARY_PATH`, then the program's `RUNPATH`, then `/etc/ld.so.cache`, then `/lib` and `/usr/lib`. `hello` carries `RUNPATH [$ORIGIN]`, meaning "the folder that holds hello", so `libmessage.so` is found when the two files sit in the same folder.

Build time and run time are separate steps. `-L. -lmessage` only tells the linker on my PC where the library is and is not stored in `hello`. At run time only `NEEDED` and `RUNPATH` count, and `RUNPATH` holds the literal text `$ORIGIN`, not a path from my PC.

## Runtime-loader choice

I chose an `$ORIGIN` runtime search path over `LD_LIBRARY_PATH`, judged against four needs: a plain `./hello` must work when both files share a folder; no host path may be stored; it must still be possible to point the program at another library while debugging; and other programs must not be affected. `$ORIGIN` meets all four. `LD_LIBRARY_PATH` fails the first, because it must be set in every shell that starts the program, and the last, because it applies to every program started from that shell.

The path is stored as `RUNPATH` rather than the older `RPATH`, because `RUNPATH` is searched after `LD_LIBRARY_PATH` and can therefore still be overridden. Bootlin's linker writes `RPATH` by default: a test link with only `-rpath` showed `(RPATH) Library rpath: [$ORIGIN]`, so I added `-Wl,--enable-new-dtags`. The choice assumes the two files are always copied together; in a Yocto image the library would instead be installed in `/usr/lib` and need no rpath.

## Problems solved

1. Toolchain archive on a Windows drive (`H:`, folder name with a space). I copied it into WSL and unpacked it under `~/toolchains`; the checksum printed `OK` and the compiler reports GCC 13.3.0.
2. Include-guard typo. The syntax check warned `extra tokens at end of #ifndef directive` because line 1 of `message.h` read `#ifndef MESSAGE)_H`, so the guard tested `MESSAGE` while defining `MESSAGE_H`. After correcting it, `aarch64-linux-gcc -Wall -Wextra -fsyntax-only main.c message.c` printed only `syntax OK`.
3. RPATH instead of RUNPATH (Bootlin's default). Fixed with `-Wl,--enable-new-dtags`; `readelf -d hello` now shows `(RUNPATH) Library runpath: [$ORIGIN]`.
4. `Exec format error` when running `./hello` on the PC. Not a fault: it is the expected result for an ARM64 program on an x86_64 CPU.

## Conclusion

The evidence shows two AArch64 files linked dynamically: `hello` needs `libmessage.so` by name and finds it through `$ORIGIN`, `print_message` exists only in the library, and `puts` comes from glibc. In practice, deploying the program means copying `hello` and `libmessage.so` together into one folder, with nothing to configure on the target.
