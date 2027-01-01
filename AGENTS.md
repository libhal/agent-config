# libhal organization guide

Guide for AI coding agents working on repositories in the
[libhal](https://github.com/libhal) GitHub organization. It works best with
the repos cloned side by side in one directory, with this file at (or
imported from) that directory's root. Each repo is its own git repository.

libhal is a portable, embedded-systems-focused hardware abstraction layer for
modern C++. The core `libhal` repo defines interface-only contracts (`i2c`,
`spi`, `can`, `adc`, `pwm`, `serial`, sensors, etc.); every other repo either
implements those interfaces for real hardware, builds utilities on top of
them, or provides the tooling that builds/tests/ships all of the above.

## ⚠️ Read this first: the org is mid-migration (v4 → v5)

Two generations of nearly everything coexist right now. **Match whatever
generation the file/folder you're editing already uses.** Don't mix patterns
across generations within one file.

|               | Old generation ("v4-era")                                         | New generation ("v5-era")                                                                                                   |
| ------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| C++ standard  | C++20                                                             | C++23 (needed for modules)                                                                                                  |
| Min compilers | gcc 11+, clang 14+, apple-clang 14+                               | gcc 14+, clang 20+, apple-clang 20+, MSVC 193.4+ (VS 17.4+)                                                                 |
| Packaging     | header-only (`package_type = "header-library"`)                   | prebuilt static library, compiled from modules                                                                              |
| Source format | `.hpp` headers                                                    | `.cppm` module interface + `.cpp` implementation                                                                            |
| Recipe base   | `libhal-bootstrap` python_requires (`.library`/`.demo`/`.app`)    | fully standalone `conanfile.py`, no python_requires                                                                         |
| CMake helper  | `libhal-cmake-util` v4, one-call `libhal_test_and_make_library()` | `libhal-cmake-util` v5, `find_package(LibhalCMakeUtil)` + `libhal_add_library()` (v4 of this tool is explicitly deprecated) |
| CMake minimum | 3.15–3.25                                                         | 4.5 (`import std`)                                                                                                          |
| Concurrency   | fully synchronous/blocking                                        | synchronous interfaces; waits go through the `hal::waiter` seam (`hal::sleep_for()`), so an RTOS or a WFI loop can sleep     |
| Namespace     | `hal::` (unversioned)                                             | `namespace hal::inline v5 { ... }` — callers never write the version suffix                                                 |

**Per-repo status** (as of 2026-12; check the repo before trusting it):

| Repo | Current state |
| --- | --- |
| `libhal` | `v4/` is stable and what applications use today. `v5/` is the redesign, released as `5.0.0-alpha.N`. |
| `libhal-util` | `v5/` (old generation, `libhal ^4`) is stable. `v6/` (new generation, `libhal 5`) is released as `6.0.0-alpha.N`. |
| `libhal-arm-mcu` | `v1/` (old generation) is stable. `v2/` (new generation, STM32F1 first) is released as `2.0.0-alpha.N`. |
| `libhal-expander` | `v1/` (old generation) is stable. `v2/` (new generation) is released as `2.0.0-alpha.N`. |
| `libhal-cmake-util` | Ships both `v4/cmake/*.cmake` (deprecated) and `v5/cmake/Libhal*.cmake` (current). |
| `libhal-sensor`, `libhal-actuator`, `libhal-linux`, `libhal-starter` and the other device repos | Still old generation. Being ported one repo at a time. |
| `libexcept`, `scatter_span`, `mp-units` (branch `libhal`) | Support libraries the new generation depends on: exception runtime, scatter spans, units. `async_context` and `strong_ptr` are no longer used by libhal v5. |
| `libhal.github.io` | Docs, one folder per libhal major version (`v5/`, `v4/`). The v5 docs are not uniformly current. See "Docs site trust guide". |

New-generation releases stay alpha until every device repo is ported. Don't
propose a final (non-alpha) release before then. Dependents take alpha
ranges, for example
`self.requires("libhal/[>=5.0.0-alpha.29 <6, include_prerelease]")`.

**Practical rule:** when extending an existing file, follow that file's own
generation. When asked to create something genuinely new with no existing
anchor, prefer the new-generation pattern (it's the migration target), but
confirm with the user first since most of the ecosystem hasn't moved yet.

**Trust code over docs when they conflict.** Example already found: the
docs site's `architecture.md` (v4-labeled) implies v4 originally used
`hal::result<T>`/Boost.LEAF-style error handling superseded by exceptions in
v5 — but `libhal`'s actual `v4/include/libhal/error.hpp` already defines the
full `hal::exception` hierarchy. The doc is a historical narrative that
wasn't fully reconciled with the shipped v4 code; the code is ground truth.

## Ecosystem map

```
Foundation      scatter_span, mp-units         (libhal is built on these)
Core            libhal                         (interfaces only, no implementation),
                libhal-util, libexcept,
                libhal-exceptions (v4 only, superseded by libexcept)
Platform        libhal-arm-mcu, libhal-linux, libhal-mac, libhal-picosdk
Board           libhal-micromod
Device          libhal-sensor, libhal-actuator, libhal-display,
                libhal-expander, libhal-input, libhal-storage, libhal-iot
USB             libhal-usb
Concurrency     libhal-freertos                (other RTOSes and threads go here)
Process/App     libhal-starter (application template), vex-irb-adapter
Tooling         ci, libhal-cmake-util, libhal-bootstrap, conan-config2,
                multiarch-gnu-toolchain, llvm-toolchain, arm-gnu-toolchain
                (deprecated), libhal-conan-index, libhal.github.io
```

- **Naming convention:** device libraries are named `libhal-<category>`, not
  `libhal-<vendor>` (e.g. a new IMU driver goes in `libhal-sensor`, not a new
  `libhal-invensense` repo).
- **Platform libraries are sorted by processor, not by brand.**
  `libhal-arm-mcu` holds Cortex-M chips from every company (STM32 does **not**
  get its own repo), and RISC-V microcontrollers will share one library too.
  In rare cases, a platform that shares nothing with the others gets its own,
  such as `libhal-picosdk`.
- **Dependency direction:** Foundation → Core → Platform/Device/USB/
  Concurrency → Board → Process/Application. Device libraries depend only on
  `libhal` core interfaces, never on a concrete platform type. Platform
  libraries may use RTOS APIs, intrinsics, inline asm, arch-specific code;
  Device and Utility libraries must build for every supported target including
  Linux/macOS.
- **Library category taxonomy:** Platform (owns registers/peripherals) /
  Device (platform-independent) / Utility (pure software, no hardware
  dependency) / Board (auto-selects the right platform
  library for a given board) / Process (composed higher-level functionality,
  e.g. sensor fusion, motor control loops) / Application (pluggable-driver
  end product, not tied to one platform).
- **The other core libraries are deliberately split out of `libhal`**
  (architecture decision A.9) specifically so their higher churn rate
  doesn't force constant major-version bumps on `libhal`, which is
  meant to stay stable for long periods.

## Error handling model

Both v4 and v5 use **C++ exceptions**, rooted at `hal::exception`:

```
hal::exception
├── hal::no_such_device
├── hal::io_error
├── hal::timed_out
├── hal::device_or_resource_busy
├── hal::operation_not_supported
├── hal::operation_not_permitted
├── hal::argument_out_of_domain
├── hal::message_size
├── hal::not_connected
├── hal::out_of_range
├── hal::resource_unavailable_try_again
├── hal::broken_pipe
└── hal::unknown
```

- `hal::exception` stores a `std::errc` code plus a `void const* instance()`
  pointer identifying which object threw (address comparison only — never
  `reinterpret_cast` it back into something usable); the class layout is
  ABI-frozen (`static_assert(sizeof(...))` guarded).
- Interface methods document `@throws hal::xxx` in Doxygen rather than
  returning error codes or `std::expected`/`std::optional`.
- Drivers must only throw `hal::exception`-derived types (exception:
  rethrowing/propagating from a user-supplied callback).
- Don't wrap every call in try/catch — only catch what you can meaningfully
  recover from; unnecessary try/catch adds code size and unwind-table search
  cost. `hal::set_terminate`/`hal::set_exception` installs a last-resort
  terminate handler (log & reset) at the application level, not in drivers.
- **Drivers never log and never halt/terminate the process.** No `printf`,
  `puts`, `std::print`, `abort`, `exit`, `std::terminate` calls, or infinite
  non-yielding loops inside a driver — that's the application's decision to
  make, not the library's.
- If an exception category is missing or you aren't sure which type should be
  used in this case, use `hal::unknown` and add a TODO comment about the error
  and what you'd think the appropriate name of the exception should be, what
  general conditions cause it, what a catcher of this exception should do with
  it, and some context about the exception.

**Decision hierarchy for any invalid-input/error situation** (most to least
preferred):

1. **Make it unrepresentable at the type level.** Template-parameter
   selectors (`hal::port<5>`, `hal::pin<17>`), strongly-typed enums,
   `consteval` constructors, bounded types, or outright removing an API that
   structurally permits invalid states (e.g. replace
   `enable_port(u8)`/`disable_port(u8)` with `configure_port(std::bitset<8>)`).
2. **Clamp/saturate** — only when the nearest valid value preserves semantic
   intent (motor power clamp: fine; I2C mux port-select clamp: NOT fine,
   since it silently talks to the wrong physical device).
3. **Throw an `hal::exception`** for everything else. This includes programmer
   mistakes that can only be found at run time: throw
   `hal::argument_out_of_domain`, for example for an address the device can't
   have. A driver never terminates, because only the application knows how to
   stop safely. If nothing catches the exception, the program still ends.

Conditions that can't be checked, or that cost too much to check, are written
down as `@pre`. Keep them rare.

An operation that takes too long throws `hal::timed_out`.

[Error Handling Guidelines](https://github.com/libhal/libhal.github.io/blob/main/v5/mkdocs/contributor_guide/error_handling_guidelines.md)
explains each step, which exception to choose, and how to clean up.

## Interface & driver design rules

- Interfaces are pure abstract classes with **no data members**, the
  smallest possible vtable (combine related operations — e.g. a single
  `i2c::transaction()` instead of separate `write`/`read`/`write_then_read`),
  and public non-virtual wrapper methods that delegate to private pure
  virtual `driver_*()` methods (e.g. `configure()` → `driver_configure()`).
  All interfaces declare `virtual ~xxx() = default;`.
- **Interface Independence Principle:** interfaces must never reference or
  return other interfaces (a `wifi` interface must not hand out a `socket`
  interface). Only IS-A/inheritance relationships between interfaces are
  allowed (e.g. `hal::advanced_can : hal::can`). Cross-interface composition
  belongs in concrete classes.
- **ABI stability:** don't break ABI without a major version bump. Breaking:
  changing a virtual's return type/calling convention, reordering virtual
  methods, reordering struct members. Safe: adding non-virtual public
  functions/overloads, appending new non-pure virtuals at the end, adding
  fields to a by-reference settings struct.
- Favor wide API contracts (the public wrapper clamps/validates so callers
  never need to pre-validate) over narrow, UB-inducing ones. Mind
  stack/RAM/ROM footprint of parameters — avoid large by-value buffers.

### New-generation (v5) driver pattern

The docs site's `driver_guidelines.md` has the design rules for drivers and
the reason for each one, and `writing_a_driver.md` shows how to write one
step by step. Read both before writing or reviewing a v5 driver. This is the
short version, plus details that those pages leave out:

- **Constructed directly, stored by value.** No `create()` factories, no
  pimpl, no allocator parameters. Concrete classes are exported from the
  `.cppm`. Member functions are defined in the `.cpp`.
- **No `acquire_*()` functions.** A class that shares a peripheral with the
  object that owns it is constructed from that object, for example
  `can::bus_manager manager(can1);`. A pool (filter banks, mux ports)
  claims a free piece in its constructor and throws
  `hal::device_or_resource_busy` when none is left.
- **Several interfaces, one core.** A driver that offers two or more
  interfaces has a core class that implements none of them, and one nested
  `final` class per interface, constructed from the core. No multiple
  inheritance, and no interface on the core: every application would link it.
  `driver_guidelines.md` has the measurements.
- **Dependencies:** a constructor parameter the object keeps is
  `hal::ref<T> [[clang::lifetimebound]]`. A buffer the object keeps is a
  `std::span` with `[[clang::lifetimebound]]`, provided by the caller.
  Parameters used only during the call are plain references.
- **Lifetimes** (`hal.lifetime`): `hal::static_ref<T>` for proven static
  storage (demo resource lists return these), `hal::ref<T>` for a borrow,
  `hal::owner<T>` from `hal::make_owner<T>(memory_resource, args...)` for
  heap objects, `hal::no_destroy<T>` for statics that never run a
  destructor.
- **Non-copyable, non-movable** when other objects refer to it or it
  registers an interrupt. Guaranteed copy elision still lets you return it.
- **Claims:** a platform driver claims its peripheral and pins, and throws
  `hal::device_or_resource_busy` on a real hardware clash. Don't add busy
  checks that exist only because the API allows asking twice for one thing.
- **Concurrency:** interfaces are synchronous. A driver that has to wait
  sleeps through `hal::sleep_for()` or a notifier from the `hal:waiter`
  partition, never a spin loop with no time limit.
- **Division:** divide a 64-bit integer by a constant with `hal::divide()`,
  not `/`, which calls a slow library function.
- **Manager scoping rule:** "if you would not describe the two things as
  the same peripheral in a datasheet, they belong in separate managers."
- **Naming:** SOC-integrated peripherals use
  `hal::<mcu_family>::<peripheral>` matching datasheet naming exactly (e.g.
  `hal::stm32f1::usart`). External device drivers use
  `hal::<device_category>::<part_number_or_name>` (e.g.
  `hal::expander::pca9685`, `hal::sensor::mpu6050`). Adapters live
  directly in `hal::`, named after the interface + construction strategy
  (e.g. `hal::bit_bang_i2c`). Concrete leaf classes are marked `final`.
- **Memory:** allocate only at construction time. No raw
  `new`/`delete`/`malloc`/`free`.

### Old-generation (v4) driver pattern

- Concrete driver classes implement the interface directly (no pimpl/
  `create()` requirement), typically constructed by ordinary constructor
  taking references/pointers to dependencies. "Manager" classes (e.g.
  `adc_manager`, `gpio_manager`, `usart_manager`) that own multiple
  channel/pin sub-objects and expose nested classes as the actual interface
  implementations are still a common pattern here too.
- Non-owning views/callables are preferred over heap-allocating types:
  `std::span`, `hal::function_ref` (aliases `tl::function_ref`, backed by a
  vendored `inplace_function.hpp`) instead of `std::function`.
- `hal::callback` (an `inplace_function`, buffer sized at 2 pointers) is
  preferred over `std::function` (allocates) or bare `function_ref`
  (lifetime footguns with temporaries) for interrupt callbacks.

## Style guide (applies to both generations)

Baseline is the C++ Core Guidelines; libhal's own rules win on conflict.
Always format via `pre-commit run -a` / clang-format — never hand-format.

- **Naming:** `snake_case` for namespaces, types, functions, variables,
  constants, enum constants. `CamelCase` for template parameters.
  `UPPER_CASE` for macros. Private/protected members prefixed `m_`.
  Function parameters prefixed `p_`.
- Prefer full words over abbreviations, *except* well-known hardware/
  protocol abbreviations (`i2c`, `spi`, `uart`, `can`, `usb`, `dma`, `adc`,
  `dac`, `pwm`, `gpio`, `irq`, `isr`, `mcu`) and the register names in
  memory-mapped register maps (`CR1`, `PCLKDIV`), which must match the
  datasheet verbatim. Add legitimate-but-unknown terms to `cspell.json`
  rather than suppressing the spellcheck.
- **Formatting:** `.clang-format` is Mozilla-based, `ColumnLimit: 80`,
  2-space indent, no tabs, `QualifierAlignment: Right` (e.g. `void const*`,
  not `const void*`), `FixNamespaceComments: true` (i.e. `}  // namespace
  hal`), LF line endings, trailing newline required, no trailing whitespace.
- **Linting:** `.clang-tidy` enables `readability-identifier-naming`,
  `modernize-*`, `performance-*`, `bugprone-*` (minus
  `modernize-use-trailing-return-type` and `bugprone-exception-escape`),
  with **`WarningsAsErrors: "*"`** — all enabled checks are hard errors in
  CI. Use `// NOLINT(check-name): reason` only for genuine false positives.
- **Doxygen comments are mandatory on all public APIs.** A pre-commit
  `doxygen-check` hook runs Doxygen with `WARN_IF_UNDOCUMENTED = YES` and
  fails the commit/CI on undocumented public symbols. Document *why/what*,
  not *how*. Style: `/** @brief ... @param p_x ... @return ... @throws
  hal::xxx ... */`, plus `@ingroup`/`@defgroup`, `@tparam`, `@note`,
  `@deprecated` as needed. Every driver and most public classes include a
  usage example in their class comment, and so does any function that is
  hard to use correctly from its signature alone (see the `style` skill).
- **Device drivers name register constants for what they are.** Use the
  datasheet's name when it explains itself (`PWR_MGMT_1` becomes
  `power_management_1`), and a descriptive name when it doesn't (`WIA2`
  becomes `magnetometer_device_id`). Each constant's comment gives the
  datasheet name, section and page, the file links the datasheet once, and
  code that relies on unusual hardware behavior cites its section and page
  too (see the `style` skill).
- **Comments describe the code as it is now.** Write for someone reading
  the file for the first time, with no knowledge of its history or of the
  conversation that produced the change. Don't mention removed code, old
  approaches, or what the code no longer does ("no longer depends on X",
  "used to need Y", "instead of the old Z"). That belongs in the commit
  message or PR description. If a reader couldn't tell from the file why a
  comment exists, delete or rewrite it.
- **Write comments and docs in plain, professional prose.** State what the
  code does and why, then stop. Leave out persuasive patterns: lists of
  negatives ("no allocation, no locks, no surprises"), "not X, but Y"
  contrasts, rhetorical setups, and stacked justifications. One clear
  reason beats three.
- **Restrictions, org-wide:**
  - Avoid macros almost entirely.
  - **Never `#include <iostream>`** in library code (unconditional ~150 kB
    binary size penalty even if unused) — host-only test code is the only
    exception.
  - No raw `new`/`delete`/`malloc`/`free` — allocate only through
    `hal::allocator` (`std::pmr::polymorphic_allocator<>`), and only at
    construction time.
  - Avoid `std::atomic` in **device** libraries specifically (portability);
    OK in platform/processor libraries.
  - Avoid `<thread>` — not available on baremetal toolchains; wait through
    `hal::sleep_for()` and the `hal::waiter` seam instead.
  - `noexcept` is discouraged as a default, not banned. It's part of the
    function type since C++17, so removing it later is an ABI break, and
    libhal wants to preserve flexibility about what can throw. Use it where
    the contract genuinely demands it — e.g. functions that must be callable
    from ISRs or destructors (`hal::waiter::notify()`, `clear()`).
  - libhal does **not** use fixed-point arithmetic (benchmarked: software
    float outperforms fixed point for general arithmetic) and does not use
    a dedicated units library for core interfaces — plain 32-bit floats +
    user-defined literals.
  - Bit literals for masks/registers: binary or hex only, never decimal or
    octal; use `'` digit separators. Use `hal::bit_modify`, `hal::
    bit_value`, `hal::bit_extract`, `hal::bit_mask::from(a, b)` from
    `libhal-util` instead of hand-rolled/anonymous magic-number bit twiddling.
  - **Explicit operator precedence** (a safety-critical requirement; style
    guide S.3.5): never rely on precedence. When an expression mixes
    operators of different levels, parenthesize each inner operation:
    `(flags & mask) != 0`, `(count != 0) and (index < size)`,
    `(index < size) ? data[index] : filler`,
    `has_remainder ? (divider + 1U) : divider`, `not (a == b)`. Arithmetic
    is always grouped, even at one level: `(a + b) - c`. Not needed for a
    chain of one logical or bitwise operator (`a and b and c`, `a | b | c`),
    unary operators/calls/subscripts, a whole argument, return value,
    initializer, or assignment right side, or a library's own operator
    notation such as Boost.UT's `expect(that % 180 == timing.ccr)` (write
    those as the library documents them).
  - **Logical operators as words** (style guide S.3.6): `and`, `or`, `not`,
    never `&&`, `||`, `!`. Only logical operators change: references keep
    `&`/`&&` (`T&&`, `i2c(i2c&&) = delete`), and address-of, the bitwise
    operators and `!=` stay as symbols.
  - Class member ordering: public → protected → private; within each
    section: types, statics, factory, constructors, destructor, methods,
    data members.
  - Avoid more than one `bool` data member (pack multiple flags into a
    `std::bitset`); avoid `bool` parameters unless it's the sole,
    self-describing parameter.
  - `[[nodiscard]]` on factory functions and anywhere discarding
    the result is almost certainly a bug.
  - Third-party libraries: prefer a Conan package dependency over vendoring.
    If vendoring is unavoidable, the first commit must be pristine upstream
    source under `third_party/<name>/`, with any local modification
    documented in a header comment block listing each change. A vendored
    library used outside a platform library must be portable — no
    allocation after construction, no POSIX/Win32 calls, no arch-specific
    intrinsics/inline asm (exceptions carved out for RTOS libs,
    platform-specific APIs, and exception-runtime libs like `libexcept`/
    `libunwind`, but only inside platform libraries).
- **C++20 modules (new generation only):** `.cppm` = module interface
  (exported API), `.cpp` = module implementation (hidden — e.g. helper
  functions, register-map details). Every exported symbol is exported
  individually (`export class ...`), never `export namespace { ... }`
  wholesale. Third-party/std headers go in the global module fragment
  (before `export module`, delimited by a bare `module;`). `import std`
  is used in libhal v5, libhal-util v6, libhal-arm-mcu v2 and
  libhal-expander v2 (LLVM only, CMake 4.5). Exception: bare-metal libc++
  without threads leaves `std::lock_guard` out of the std module, so a file
  that uses it also includes `<mutex>` in its global module fragment. Headers (`.hpp`)
  are legacy/compatibility-only now — for wrapping third-party C APIs in
  the global module fragment, or for toolchains without modules support.
  When headers are used: `#pragma once` only (no `#ifndef` guards), strict
  include order (C stdlib → C third-party → C++ stdlib → C++ third-party/
  libhal ecosystem → local with `""`).
- **Versioned inline namespaces (new generation):**
  every library puts its major version in its namespace, always as the last
  part: `namespace hal::inline v5 { ... }` in libhal,
  `namespace hal::usb::inline v1 { ... }` in libhal-usb,
  `namespace hal::sensor::inline v2 { ... }` in libhal-sensor. Consumers write
  `hal::foo`, never `hal::v5::foo`. A library with API docs also needs its
  `doxygen_filter.py` to remove the version.
- **Memory-mapped I/O:** register maps are `volatile`-member,
  standard-layout structs, scoped to an anonymous namespace inside the
  module/file's `.cpp`. Obtain a register-map pointer only via
  `reinterpret_cast` from a named `constexpr std::uintptr_t` base address
  (the one sanctioned use of that cast). Verify layout with
  `static_assert(sizeof(...))`/`static_assert(offsetof(...))` against the
  datasheet. `volatile` is mandatory — the compiler may otherwise hoist or
  eliminate accesses.
- **Boost.UT test files:** `#include <boost/ut.hpp>` must be the *last*
  include in a file — it overloads `operator<<` for `ostream` in a way that
  can conflict if included earlier.

## Build & package tooling

- **Conan** ≥2.2 (≥2.18 per the getting-started docs) is the package
  manager; **CMake** is the build backend (Ninja generator). One-time org
  setup: `conan config install https://github.com/libhal/conan-config2.git`
  then `conan hal setup` (installs the `conan hal` command extension and
  registers libhal's Conan remote/profiles, e.g. `hal/tc/gcc`,
  `hal/mcu/stm32f103c8`, `hal/mcu/lpc4078`).
- **Toolchains** (`multiarch-gnu-toolchain` for GCC incl.
  `arm-none-eabi-gcc`; `llvm-toolchain` for Clang with full C++20 modules
  support) are Conan tool-requires selected via **Conan profiles** — never
  referenced directly inside a library's own `conanfile.py`.
- **Bugs in code we don't control**, such as LLVM, the Arm GNU toolchain or
  picolibc: fix them with a **patch file** in the recipe of the package that
  ships them. Don't write recipe code that edits the text, for example with
  `replace_in_file()`. A patch shows exactly what changes, and it can be
  proposed to the project that has the bug.
  - Put it in `patches/`, with the name and version of what it patches, such as
    `patches/picolibc-23.patch`. If the line numbers differ between versions,
    add one file per version.
  - Start the file with a short explanation of the bug.
  - Apply it with `patch()` from `conan.tools.files`, so that creating the
    package fails if the patch doesn't fit.
  - Test it by creating the real package. Archives for Windows can have
    different line endings.
  - This is for small changes, such as a few lines of a linker script. For a
    bigger one, ask the maintainer first.
  - Example:
    [llvm-toolchain#69](https://github.com/libhal/llvm-toolchain/pull/69)
- **Old-generation `conanfile.py` pattern:**
  ```python
  python_requires = "libhal-bootstrap/[>=4.3.0 <5]"
  python_requires_extend = "libhal-bootstrap.library"   # or .demo / .app

  def requirements(self):
      self.requires("libhal/[^4.x.y]", transitive_headers=True)
      self.requires("libhal-util/[^5.x.y]", transitive_headers=True)

  def package_info(self):
      self.cpp_info.libs = ["libhal-<name>"]
      self.cpp_info.set_property("cmake_target_name", "libhal::<name>")

  def package_id(self):
      self.info.python_requires.major_mode()
  ```
  `libhal-bootstrap` (a python_requires-only repo) centralizes `layout()`,
  `generate()`, `build_requirements()` (ninja, `cmake/[>=3.28 <5]`,
  `libhal-cmake-util/[^4.x]`, `test_requires("libhal-mock")`,
  `test_requires("boost-ext-ut/2.3.1")`), `validate()` (C++20 min,
  gcc 11+/clang 14+/apple-clang 14+), and `package()`. Its
  `add_library_requirements()`/`add_demo_requirements()` helpers inject the
  right `libhal`/`libhal-util`/platform dependency automatically.
- **New-generation `conanfile.py` pattern:** fully standalone, no
  `python_requires` — defines its own `_min_cppstd = "23"`,
  `_compilers_minimum_version` (gcc 14+/clang 19+/apple-clang 19+/
  MSVC 193.4+), `validate()`, `build_requirements()`
  (`cmake/[^4.5.0]`, `ninja/[^1.3.0]`, `libhal-cmake-util/[^5.0.16]`,
  `boost-ext-ut/2.3.1`), `layout()`, `generate()`. `build()` runs
  `cmake.ctest(["--output-on-failure"])` directly (respects Conan's
  `tools.build:skip_test` conf). `package_info()` sets
  `cmake_find_mode = "none"` since the real CMake config comes from
  `libhal_install_library()`.
- **`package_id()`:** header-only old-gen packages typically call
  `self.info.clear()` (settings-independent, one binary regardless of
  compiler/arch); platform packages remove/normalize a `platform` option so
  binaries aren't needlessly re-split per sub-variant.
- **CMakeLists.txt, old generation:** `cmake_minimum_required(VERSION
  3.15)` (up to 3.25 in some repos); one-call macro
  `libhal_test_and_make_library(LIBRARY_NAME ... SOURCES ... TEST_SOURCES
  ... [PACKAGES ...] [LINK_LIBRARIES ...])` from `libhal-cmake-util` v4
  wraps `add_library`, applies `-g -Werror -Wall -Wextra -Wshadow
  -fexceptions -fno-rtti`, builds the Boost.UT test executable, and calls
  `install()`. Cross-compiling builds skip test *execution* (still built).
- **CMakeLists.txt, new generation:** `cmake_minimum_required(VERSION 4.5)`
  (`import std`); pattern is
  `find_package(LibhalCMakeUtil REQUIRED)` →
  `libhal_project_init()` →
  `libhal_add_library(<name> MODULES modules/*.cppm SOURCES ...)` →
  `target_link_libraries(<name> PRIVATE <deps>)` →
  `libhal_apply_compile_options(<name>)` →
  `libhal_install_library(<name> NAMESPACE libhal PACKAGE_NAME libhal-<name>)`
  →
  `libhal_add_tests(<name> TEST_NAMES <test1> <test2> ...)`.
  Other helpers: `libhal_add_executable`, `libhal_build_demos`/
  `libhal_build_apps`, `libhal_setup_clang_tidy`, `libhal_apply_asan`, and
  binutils helpers (`libhal_create_hex_file_from`, `_binary_file_from`,
  `_disassembly_from`, `_print_size_of`). **`libhal-cmake-util` v4 is
  explicitly deprecated** in favor of v5 — don't add new consumers of the
  v4 macros.
- **Demos:** every driver/platform repo has a self-contained `demos/`
  directory that is its *own* Conan sub-package (own `conanfile.py`,
  `CMakeLists.txt`, `CMakeUserPresets.json`), used as a real-hardware smoke
  test — not part of the library's own build. Standard layout:
  - `demos/main.cpp` — installs a terminate handler (blinks a status LED,
    prints diagnostics), calls `initialize_platform()` then `application()`.
  - `demos/resource_list.hpp`/`.cppm` — a `struct resource_list` of
    `std::optional<T*>` (or equivalent) for shared resources (`led`,
    `clock`, `console`, `reset` callback).
  - `demos/platforms/<chip>.cpp` — one `initialize_platform()` per target
    MCU (e.g. `lpc4078.cpp`, `stm32f103c8.cpp`, `stm32f411re.cpp`).
  - `demos/applications/<driver>.cpp` — one `application()` per demoed
    driver/peripheral.
  Build/run with `conan build demos -pr <platform-profile> -pr
  <compiler-profile>`.
- **Docker:** `libhal/Dockerfile` (Ubuntu 24.04, gcc-14, Clang/LLVM 21,
  Conan via pipx) is the reference dev container; it self-tests by cloning
  `libhal-arm-mcu` and building it against an `stm32f103c8` profile —
  useful as a known-good baseline environment.
- **Build type:** defaults to `MinSizeRel` (favors code size, typical for
  embedded); `Debug`/`Release` also available via `-s build_type=...`.
  For the header-only `libhal` core package itself, `-s build_type` only
  affects the unit test build, not distributed headers — and avoid
  building `libhal` core's own unit tests with a cross/platform profile
  (`-pr lpc4078` etc.), since the tests need to actually execute on the
  build machine.

## Testing

- **Boost.UT** (`boost-ext-ut`, Conan package) is the universal unit test
  framework org-wide — chosen for zero macros and fast compile times.
- **File naming:** `tests/<name>.test.cpp`, mirroring the `include/`/`src/`/
  `modules/` structure 1:1 (e.g. `tests/imu/mpu6050.test.cpp` ↔
  `include/.../imu/mpu6050.hpp`). `tests/main.test.cpp` is typically an
  empty/placeholder `int main() {}` reserved for ordered tests — don't
  couple tests to each other.
- **Structure inside a test file:** an anonymous-namespace mock class
  deriving from the interface and overriding its `driver_*()` virtuals to
  record calls; free test functions using `boost::ut`'s string-literal
  `_test` operator with lambda bodies; the comment convention **`// Setup` /
  `// Exercise` / `// Verify`** inside each test lambda (this codebase's
  Arrange-Act-Assert naming); assertions via `expect(...)` / `expect(that %
  lhs == rhs)`; `skip / "name"_test = [&]() {...}` to mark pending tests.
  Test functions are typically called explicitly from `int main()` rather
  than relying on ut's auto-registration.
- Driver libraries needing mocked dependencies can find them in `libhal-util`.
  `libhal-mock` is no longer used.
- **Running tests:** new-generation `conanfile.py`'s `build()` calls
  `cmake.ctest(["--output-on-failure"])` directly; old-generation relies on
  the CMake macro registering a CTest target. Either way, tests are skipped
  (not built to execute) automatically when cross-compiling. Simply execute
  `conan build . -pr:a hal/tc/<insert_toolchain>`. Skip adding the profile to
  build for the current machine.
- **Benchmarks on hardware run at two clock speeds.** Always measure at the
  MCU's maximum clock, as the demos configure it (72 MHz on the STM32F103),
  because that's how most systems run. Also measure at the reset clock (8 MHz
  on the STM32F103), where flash has no wait states, to show how much of a
  difference comes from code layout and wait states. Report both, maximum
  first.

## CI, versioning, and contribution process

- **Reusable CI workflows live in the `ci` repo**, consumed by every other
  repo as `uses: libhal/ci/.github/workflows/<name>.yml@5.x.y` (the `@5.x.y`
  moving tag is the standard way to pin). Current workflows:
  `library_check.yml` (primary library CI entrypoint — test/lint/doc
  validation), `lint.yml` (clang-format check), `tests.yml` (unit tests
  across Linux/macOS, optional Windows/coverage), `app_builder2.yml`
  (builds an application for a platform), `package_and_upload.yml` /
  `package_and_upload_all.yml` (build+upload a Conan package for one or all
  platforms), `docs.yml` / `api_docs_gen.yml` (Doxygen doc validation/
  deploy). **Deprecated, still present but don't reference them for new
  work:** `app_builder.yml`, `demo_builder.yml`, `deploy.yml`,
  `deploy_all.yml`, `deploy_linux.yml`, `deploy_mac.yml`.
  Internal-only: `rebase.yml`, `self_check.yml`, `take.yml`.
- **Semantic versioning**, git-tag driven. Tags are bare (`4.23.0`, no `v`
  prefix). The version bump is driven by keyword tags in the commit message,
  not conventional-commit types:
  - `(minor)` — a new interface/API/type added to the public surface.
  - `(patch)` — bug fixes that align behavior to spec, performance/size
    improvements, or *any* change under `include/libhal/experimental/`
    (that directory is explicitly exempt from API/ABI stability guarantees
    regardless of change size).
  - **Keywords are only for shipped code:** the modules, sources, headers
    and build files that make up the package other projects use. Changes to
    `demos/`, tests, benchmarks, docs, CI or scripts never get `(patch)` or
    `(minor)`, even when they fix a bug or speed something up. Demos only
    show how the library works, so changing them releases nothing.
  - **No `(major)` keyword** (decided 2026-10; it fails the release run).
    Major versions — an intentional API/ABI break or **behavior change**,
    meant to be rare — are started by hand: publish the new line's first
    tag (`N.0.0-alpha.1` or `N.0.0`) yourself.
  - Accidental/unintended breaking changes should be rolled back and
    replaced with a non-breaking alternative, not shipped as a surprise
    major bump.
  - **Version lines:** repos with several major-version directories (`v4/`
    + `v5/`) release each one independently. A line only sees its own tags
    and only counts commits that touch its directory; a commit touching
    several directories releases each line. Only commit *subjects* count
    (bodies are ignored). The highest keyword since the last release wins
    (several `(patch)` commits make one patch release).
    A line with only `N.0.0-alpha.K` tags cuts the next alpha on either
    keyword. This is the reusable `ci` workflow `semantic_release.yml`
    (logic in `ci/.github/scripts/semantic_release.py`, ci#129); older
    repos still use `paulhatch/semantic-version` in their own
    `.github/workflows/semantic-release.yml`, where `(major)` still works.
- **Contribution norms** (from the shared
  [`CONTRIBUTING.md`](https://github.com/libhal/.github/blob/main/CONTRIBUTING.md)
  in `libhal/.github`; `libhal`, `libhal-util`, `libhal.github.io` and `ci`
  have their own): comment
  `.take` on an issue to self-assign (backed by `take.yml`); commit
  messages should follow https://cbea.ms/git-commit/; PRs should be small
  and single-feature, with as many commits as they need; **a change with
  several parts must be a stack of PRs**, one for each part (see the
  `pull-requests` skill); each PR should have an associated issue, which a
  stack can share (exceptions for typo/doc fixes or removing unnecessary
  headers). No CODEOWNERS files exist in this org. No issue/PR
  templates exist either — don't assume any.
- **Delete merged branches:** after a pull request merges, delete its
  branch and worktree locally and, where GitHub doesn't do it on merge,
  remotely. Squash merges mean "merged" is judged by the merged pull
  request's head, not `git branch --merged`; see the `pull-requests` skill.
- **License header** — Apache-2.0, prepended to essentially every source/
  config file:
  ```
  // Copyright 2026 <insert human author's name> and the libhal contributors
  //
  // Licensed under the Apache License, Version 2.0 (the "License");
  // you may not use this file except in compliance with the License.
  // You may obtain a copy of the License at
  //
  //      http://www.apache.org/licenses/LICENSE-2.0
  //
  // Unless required by applicable law or agreed to in writing, software
  // distributed under the License is distributed on an "AS IS" BASIS,
  // WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  // See the License for the specific language governing permissions and
  // limitations under the License.
  ```
  Use `#`-style comments for Python/CMake/YAML. Newer files (2026-dated,
  mostly under `v5`/`v6`/`v2` folders) use a single year
  (`Copyright 2026 <insert human author's name> and the libhal contributors`) instead of a
  range — set the year(s) to when the file was actually created/last
  substantially edited, not copy-pasted from an older file verbatim.

## Docs site trust guide (`libhal.github.io`)

The docs site mixes mkdocs-material (narrative docs) with a
Sphinx+Doxygen+Breathe API reference. The narrative docs have one folder per
libhal major version: `v5/mkdocs/`, published at `libhal.github.io/5/`, and
`v4/mkdocs/`, published at `libhal.github.io/4/`. Use `v4/` when working on
v4-era code; it only takes fixes. The v5 docs are **not uniformly
up to date** — some contributor-guide pages carry a banner reading "these
docs use v4 and do not represent v5," while others have already been
rewritten for v5 with no such banner. When something in this guide
doesn't cover what you need, go straight to the trustworthy (v5-current)
pages first:

**Treat as current (v5), read for deep dives:**
- `v5/mkdocs/contributor_guide/driver_guidelines.md` — the design rules for
  drivers, with the reason for each one
- `v5/mkdocs/contributor_guide/interface_guidelines.md` — the rules for
  designing interfaces, with the reason for each one
- `v5/mkdocs/contributor_guide/error_handling_guidelines.md` — how to avoid an
  error, which exception to throw, and when to catch one
- `v5/mkdocs/contributor_guide/writing_a_driver.md` — how to write a driver
  step by step, with the TMP102 as the example
- `v5/mkdocs/contributor_guide/style.md` — full style guide (this file's style
  section is a condensed version of it)
- `v5/mkdocs/contributor_guide/philosophy.md` — the D.1–D.10 design tenets
  (multi-targeted, general, safe/reliable, tested, fast builds, portable,
  explicit-over-implicit, memory safety through ownership, fast/compact,
  minimalist)
- `v5/mkdocs/contributor_guide/ecosystem.md` — what each repo is for,
  which ones are ready for v5, and which library a new driver goes in
- `v5/mkdocs/contributor_guide/design_decisions.md` — the most important design
  decisions of libhal 5, and the reasons for each one
- `v5/mkdocs/contributor_guide/device_library.md` — how to create a device
  library from the template
- `v5/mkdocs/getting_started.md`, `v5/mkdocs/user_guide/fundamentals.md` and
  `v5/mkdocs/user_guide/interfaces.md` — how applications use libhal
- `v5/mkdocs/user_guide/error_handling.md` — practical guide to the current
  `hal::exception` hierarchy for library *users* (as opposed to the
  contributor-guide decision-hierarchy doc for library *authors*).

**Treat with caution:**
- `v5/mkdocs/contributor_guide/board_library.md` — how to create a board
  library. Its banner lists the parts that will still change.

**Not yet written anywhere:** a single canonical v4→v5 migration guide.
The v4→v5 differences in this guide were reconstructed by diffing the
v4-banner pages against their v5-current counterparts.
