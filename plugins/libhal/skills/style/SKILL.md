---
name: style
description: libhal code and design rules that aren't in the docs site's style guide yet. Use when writing, porting or reviewing C++ in any libhal repository, including doc comments, driver APIs, enums, constants and helpers.
---

# libhal style rules (not yet in the docs)

The full style guide is the docs site's
[`style.md`](https://github.com/libhal/libhal.github.io/blob/main/mkdocs/contributor_guide/style.md).
Read it first. The rules below were agreed in code review but haven't been
added there yet. When one of them lands in `style.md`, replace it here with
a link.

## Doc comments

- **Preconditions use `@pre`.** Write context preconditions (which interrupt
  or core may call a function, what must not run at the same time) and other
  preconditions that cause undefined behavior as Doxygen `@pre` paragraphs.
  They render as their own section and are easy to find when contracts
  (`pre(...)`) arrive. Ordinary parameter docs stay plain text.

  ```cpp
  /**
   * @pre Not called from an interrupt that can preempt the lap interrupt.
   */
  ```

- **Blank line before a list.** Put an empty ` *` line between the sentence
  that introduces a list and its first `- ` item.

- **Usage examples.** Every driver, and most other public classes, show how
  to use them in their class comment: after the description, a `Usage:` line
  and a short fenced `cpp` code block that constructs the object with its
  dependencies and makes the common calls. Settings structs, exception types
  and small value types whose use is clear from their members don't need one.

  ````cpp
  /**
   * @brief Driver for the TCA9548A 8-channel I2C multiplexer
   *
   * ...
   *
   * Usage:
   *
   * ```cpp
   * hal::no_op_lock lock;  // everything runs in one context
   * hal::expander::tca9548a mux(i2c, lock);
   * hal::expander::tca9548a::i2c bus2(mux, 0b0000'0100);
   * // Pass bus2 to a device driver in place of the upstream I2C bus.
   * ```
   */
  ````

  Give a function its own example when its signature and description aren't
  enough to use it correctly: calls that must happen in a set order, a
  parameter that needs setup (a bitmask, a callback, a lock that must differ
  from another lock), or several objects that must be set up together. Show
  a setup rule as an example rather than explaining it in prose.

  Examples must match the real API. Copy them from a demo or test that
  compiles, and update them when the API changes.

## Naming

- **Follow the standard's vocabulary.** If the C++ standard library has a
  name for the concept, use it, and make the type satisfy the concept the
  name implies. A range type is a `*_view` that models `std::ranges::view`
  (for example `hal::set_bits_view`, modeled on `std::ranges::iota_view`).
- **Getter and setter share one name** and differ by argument:
  `frequency(hertz)` sets, `frequency()` gets. The same goes for the
  private virtuals: `driver_frequency(hertz)` and `driver_frequency()`. No
  `get_` or `read_` prefix.
- **Avoid names that collide with another interface's concept.** A mux's
  downstream bus is `tca9548a::i2c`, not `channel`, because `channel`
  already means something for ADCs and PWMs.
- Say **"implementation"** for whatever implements a libhal interface. A
  "platform driver" only works on one target; an interface such as
  `hal::i2c` can also be implemented on top of other interfaces.

## Code layout

- **Constants next to their use.** A constant used by one function is
  declared inside that function. Namespace scope is only for constants that
  several functions share, or that namespace-scope objects need, and then
  directly above the first use.
- **Settings structs and enums nest inside their driver class**, not at
  namespace scope. (Exception: a nested struct with default member
  initializers can't be the default argument of its enclosing class's own
  constructor; that one goes at namespace scope.)
- **Fold single-caller helpers** into their caller, then measure. Keep a
  helper when folding it grows the binary (for example, a shared
  `[[noreturn]]` throw helper beat three inline `throw`s by 72 B), and say
  so with the numbers.
- **Prefer plain expressions:** `value >> 4`, `mask |= 1U << pin`,
  `hal::bit_is_set()`. Skip a `std::bitset` or temporary that adds nothing.

## Types

- **Every enum declares its underlying type**, for example
  `enum class mode : hal::u8`. GCC and Clang disagree on the default enum
  size for Arm (GCC small, Clang `int`), and `-fshort-enums` is not used.
- **Leave an infinite loop's body empty**, with the comment inside the
  braces. Clang deletes `while (true) { continue; }` entirely (C++ forward
  progress); only an empty body is exempt.

  ```cpp
  while (true) {
    // Wait for the watchdog to reset the chip.
  }
  ```

## Driver state

- **Don't cache hardware state that can go stale.** A reset, a brownout or
  another bus master can change the chip behind the driver. Select the mux
  port or the ADC channel on every operation rather than remembering the
  last one.
- **Don't cache state that isn't reused.** Derive it from the hardware.
- **But keep a few bytes of RAM when deriving costs flash or precision.**
  For example, the STM32F1 PWM stores its duty cycles: deriving them from
  the compare registers cost 120 B of flash to save 20 B of RAM, and lost
  precision after a frequency change. Measure both ways before removing a
  field.

## Locking: drivers that hand out several objects

A driver that hands out several objects sharing one chip's state (mux I2C
adapters, a TLA2528's ADC and pin objects, an MCU's ADC channels or CAN
pieces) takes a **required** `hal::ref<hal::basic_lock>` as the constructor
parameter **right after the bus**:

```cpp
tca9548a(hal::ref<hal::i2c> p_i2c, hal::ref<hal::basic_lock> p_lock,
         hal::byte p_address = default_address);
```

- Hold it across each multi-transaction operation (select the port, then do
  the transaction) and while an object claims or releases its piece.
- It must not be the bus's own lock (for example the one inside a
  `hal::thread_safe_i2c`). The order is always driver lock, then bus lock;
  passing the bus's lock deadlocks on the first call.
- Single-context programs pass a `hal::no_op_lock`.
- A single driver object used from two threads is the caller's job (wrap
  it); such a driver doesn't take a lock.
- Bare-metal libc++ without threads leaves `std::lock_guard` out of the std
  module. Include `<mutex>` in the global module fragment and use
  `std::lock_guard`, with
  `// NOLINTNEXTLINE(modernize-use-scoped-lock)`.

Why: behind a mux the devices usually share an address. An interleaved port
select sends the write to an identical device on another port, and it
succeeds silently.

## Libraries and ABI

- **A library never holds another library's concrete type by value.** It
  holds interfaces by reference. Then only libhal core's interfaces (no data
  members) need a stable ABI. Board libraries must construct concrete
  platform types, so their `package_id()` uses
  `self.info.requires["<platform>"].full_version_mode()`.
- **Atomics in libhal-util** are allowed if util still builds for every core.
  A util type that uses them is for platform libraries only (some cores
  can't link read-modify-write atomics); device drivers must not use it.

## Demos (libhal-arm-mcu)

- **Demo applications run on every supported chip.** They don't import or
  construct chip-specific drivers (`hal.arm_mcu.stm32f1`,
  `hal::stm32f1::usart`); those go in `demos/platforms/<chip>.cpp` and reach
  the application through the resource list. `hal::cortex_m` functions are
  fine to call directly, since every target is a Cortex-M.

## Vendor documents

- **Link vendor PDFs, don't commit them.** ST, NXP and Arm don't grant a
  redistribution right. Cite documents by number, revision and section in
  code (for example "RM0008 Rev 21, 9.2.1").
- **Every register and bit constant cites the datasheet.** A reader should
  be able to check each value against the datasheet without searching it.
  - Above the register constants, name the document with its number,
    revision and date, and link it.
  - Give each register address and bit constant a `///` comment that says
    what it is and what it does, in plain words, using the datasheet's
    name for it. End the comment with the section or table and a link to
    the page (`#page=N` opens a PDF at that page). Constants that share a
    table can point to the first one.
  - Where code depends on hardware behavior a reader wouldn't guess (a
    register that updates one byte at a time, a conversion time, a reserved
    bit that must be kept), explain the behavior next to that code and
    cite its section and page. When a write sets several bits, list what
    each one does.
  - Add a link to the datasheet at the end of the driver's class comment.
  - Page numbers are the PDF's page numbers, for the revision you name.
    Check them against the document; don't guess.
  - If the vendor doesn't serve the PDF at a stable URL, link the product
    page, and still give the document number, revision, section and page.

  ```cpp
  // TMP102 datasheet, SBOS397I (June 2024):
  // https://www.ti.com/lit/ds/symlink/tmp102.pdf
  namespace {
  /// Pointer register value that selects the read-only temperature register.
  /// Section 6.5.1, Table 6-7:
  /// https://www.ti.com/lit/ds/symlink/tmp102.pdf#page=16
  constexpr hal::byte temperature_register = 0x00;
  /// SD, bit 0 of the configuration register's first byte. 1 shuts down
  /// everything but the I2C interface once the current conversion finishes, so
  /// the sensor draws under 0.5 µA. Section 6.5.3.1, Table 6-10:
  /// https://www.ti.com/lit/ds/symlink/tmp102.pdf#page=17
  constexpr hal::byte shutdown = 0b0000'0001;
  }  // namespace

  tmp102::tmp102(hal::ref<hal::i2c> p_i2c, hal::byte p_address)
    : m_i2c(p_i2c)
    , m_address(p_address)
  {
    // The configuration register is two bytes, and the sensor updates its
    // registers one byte at a time (section 6.5.3, Tables 6-10 and 6-11:
    // https://www.ti.com/lit/ds/symlink/tmp102.pdf#page=17). So this writes
    // only the first byte, with SD = 1 and every other bit 0:
    //
    // - OS = 0: no conversion yet.
    // - R1 and R0 are read only, so writing 0 to them does nothing.
    // ...
  }
  ```
