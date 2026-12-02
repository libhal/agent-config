---
name: build-and-test
description: How to build, test, lint, format and measure libhal packages with Conan and CMake, including cross builds, testing against unreleased dependencies, and the build-cache traps that silently use stale code. Use before building or testing any libhal repository.
---

# Building and testing libhal packages

Setup, once: `conan config install https://github.com/libhal/conan-config2.git`,
then `conan hal setup`. Profiles come from there: toolchains `hal/tc/*`
(`llvm-23`, `gcc-14`, ...), host OS `hal/os/*` (`linux_x86_64`, `mac_arm`,
...), microcontrollers `hal/mcu/*` (`stm32f103c8`, `lpc4078`, ...).

The new-generation repos (libhal v5, libhal-util v6, libhal-arm-mcu v2,
libhal-expander v2) need LLVM: they use C++20 modules and `import std`.
Run commands from the repo root and pass the version directory (`v5`, `v2`).

## Host build with unit tests and clang-tidy

```sh
conan build v2 -pr:a hal/tc/llvm-23 -pr hal/os/mac_arm
```

- `-pr:a` applies the toolchain to build and host. The OS profile goes on
  the host only (`-pr`, without `:a`), and after the toolchain.
- On Linux use `hal/os/linux_x86_64` (or `linux_arm`).
- Tests are Boost.UT executables run by CTest during `build()`.
- **clang-tidy only runs in `conan build` on your checkout.** `conan create`
  builds an exported copy that has no `.clang-tidy`, so tidy is skipped
  ("No .clang-tidy found"). Cross builds skip it too. Something only built
  with `conan create` has never been linted.
- Tidy warnings are errors. To see every error at once instead of the first,
  source `build/<profile dir>/generators/conanbuild.sh` and run
  `ninja -k 0` in the build directory.

## Cross build for a microcontroller

```sh
conan create v2 --version=latest -pr:a hal/tc/llvm-23 -pr:h hal/mcu/stm32f103c8
conan build v2/demos -pr:a hal/tc/llvm-23 -pr:h hal/mcu/stm32f103c8
```

- Unit tests are built but not run when cross compiling.
- Demos depend on the library's `latest` package: create it from the branch
  you're measuring first, or the demos link whatever was created last.

## Testing against unreleased dependencies

1. Create each changed dependency as `latest`:
   `conan create v5 --version=latest ...` in that repo.
2. Write a profile with `[replace_requires]`:

   ```ini
   [replace_requires]
   libhal/*: libhal/latest
   libhal-util/*: libhal-util/latest
   ```

3. Add it to the dependent's build: `-pr:a <that profile>`.

The same trick pins an older release, for example
`libhal/*: libhal/5.0.0-alpha.27`, to build a branch that predates an API
change.

Remove the `latest` packages from the local cache when you're done
(`conan remove "libhal/latest" -c`). A stale `latest` or unpublished
`5.0.0` in the cache wins over published alphas in version ranges.

## Traps that build against stale code

- **Changed a dependency's version? Delete the build directory.**
  New-generation packages find dependencies through CMake's prefix path,
  and `CMakeCache.txt` keeps `<pkg>_DIR` from the first configure, so the
  build keeps using the old package's modules. Delete
  `v2/build/<profile dir>` by its literal path.
- **A stale tool path** in the cache (for example `clang-scan-deps` from a
  removed LLVM package) gives "No such file". Same fix.
- **`--build=missing` doesn't rebuild the package you're creating** when a
  binary with the same recipe revision and package ID exists, even though a
  `latest` dependency changed. Add `--build="<package>/*"`.
- **Re-export a dependency after editing it** (`conan export` or
  `conan create`), or the cache keeps the old recipe.

## Formatting and spelling

- libhal formats with the **latest clang-format release**, pinned in each
  repo's `.pre-commit-config.yaml` (`mirrors-clang-format`). Format through
  `pre-commit run -a` (or `--files <changed files>`), so you run the same
  version CI checks with. A different version can reformat lines CI leaves
  alone.
- When a new clang-format release comes out, bump the pin in every repo
  that has one, reformat, and open those pull requests together.
- Where a repo has no pre-commit config, run `git clang-format` with the
  same version, so only changed lines are touched.
- clang-format can wrap a long `// NOLINT(...)` comment and break it. Put
  the comment on the line before as `// NOLINTNEXTLINE(...)`.
- Add real words cspell doesn't know to `cspell.json`; don't suppress it.

## Measuring code size

Size matters in every driver change. Measure, don't estimate:

- Per function: `llvm-nm -S --size-sort -C <file>.elf` (or on the object
  file). Report absolute sizes per function, for example "constructor is
  48 B".
- Per section: `llvm-size <file>.elf`. Report `.text` and the unwind tables
  (`.ARM.exidx`, `.ARM.extab`) separately when exceptions are involved.
- Demo totals also count whatever the demo pulls in (clocks, consoles), so
  use per-function sizes to compare a change.
- Build with the release build type the package ships (`MinSizeRel`).
