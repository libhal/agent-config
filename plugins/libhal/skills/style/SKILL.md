---
name: style
description: libhal code and design rules that aren't in the docs site's style guide yet. Use when writing, porting or reviewing C++ in any libhal repository, including doc comments, driver APIs, enums, constants and helpers.
---

# libhal style rules (not yet in the docs)

The full style guide is the docs site's
[`style.md`](https://github.com/libhal/libhal.github.io/blob/main/v5/mkdocs/contributor_guide/style.md).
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
- **Derive constants from their source values.** Write the numbers the
  datasheet or protocol gives, such as 2,048 steps for 33 A, or a 0.01°
  step. Let `constexpr` code and mp-units work out the rest. Don't compute
  a product, ratio or unit conversion by hand and paste the result in: a
  reader can't check `515'625` against the datasheet, but can check 33 A
  and 2,048.

  ```cpp
  // -2,048 to 2,048 is -33 A to 33 A.
  constexpr hal::i64 full_scale_steps = 2'048;
  constexpr hal::microamperes full_scale = 33 * mp_units::si::ampere;
  constexpr hal::microdegrees angle_step = 1 * centidegree;
  ```

  Check the size afterwards. If mp-units arithmetic ends up running at run
  time, fold it into a `constexpr` quantity. For example,
  `ice_point + delta<degree_Celsius>(reading)` cost 168 B on the STM32F103.
  A `constexpr` 0 °C plus `reading * one_degree` cost nothing extra.
- **Name the mp-units units a driver builds for itself.** A prefixed or
  derived unit that a protocol needs, like the 0.01° step above, gets a
  short name, so the lines that use it stay readable. mp-units units are
  `constexpr` objects, not types, so name them with `constexpr auto`, not
  `using`. Follow "Constants next to their use" for where the name goes.

  ```cpp
  constexpr auto degree = mp_units::angular::degree;
  constexpr auto centidegree = mp_units::si::centi<degree>;
  constexpr auto decivolt = mp_units::si::deci<mp_units::si::volt>;
  ```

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
- **Discard a result with `std::ignore`**, not with a cast to `void`. If it
  isn't obvious why the result doesn't matter, say so in a comment.

  ```cpp
  // This can't fail: the pipe is empty, and both of its ends are open
  std::ignore = ::write(m_stop_input, &anything, sizeof(anything));
  ```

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

## Drivers with several interfaces

A driver that offers two or more interfaces is split into a **core class that
implements none of them** and one nested `final` class per interface,
constructed from the core:

```cpp
hal::stm32f1::can can1(lock, { .baud_rate = 500 * kHz });  // no interface
hal::stm32f1::can::bus_manager bus_manager(can1);  // hal::can_bus_manager
hal::stm32f1::can::transceiver transceiver(can1, receive_buffer);
```

- The core owns the peripheral or device, its claims, its interrupts and the
  shared state. Its constructor leaves the hardware ready to use.
- Each nested class keeps a `hal::ref` to the core, plus what only that
  interface needs, such as the transceiver's receive buffer.
- A driver with one interface implements it directly.
- `mpu6050`, `tla2528` and the RMD motor drivers have this shape.

Don't put one of the interfaces on the core, and don't inherit from several
on one class. Constructing an object links every virtual function of its
class, called or not, so every application pays for the interfaces on the
core, even ones it never uses.

The STM32F103 CAN driver shows the cost. It offers three interfaces:

- `hal::can_transceiver` sends and receives messages;
- `hal::can_bus_manager` sets the baud rate and recovers from bus-off;
- `hal::can_interrupt` calls a function for each message received.

Two small test programs were built with the driver laid out in four ways. One
uses only the transceiver, to send a message. The other uses all three
interfaces. These are each program's total code size, in bytes (LLVM 23,
`MinSizeRel`):

| Driver layout | Program using only the transceiver | Program using all three |
| --- | ---: | ---: |
| Core implements no interface (the rule) | 12,704 | 14,544 |
| Core implements the bus manager | 13,252 | 14,488 |
| Core implements the transceiver | 12,568 | 14,432 |
| One class inherits all three | 13,284 | 14,368 |

With the rule, the program that needs one interface is up to 580 B smaller,
and the program that needs them all is at most 176 B larger.

Making the transceiver the core is slightly smaller, but then the bus can't be
set up without a receive buffer. Inheriting several interfaces has the same
problem, and makes functions they share, such as `baud_rate()`, ambiguous.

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
- **Keep received data as the bytes that arrived, and decode on read.** A
  struct that holds a device's replies or a protocol packet stores the raw
  bytes, plus a little metadata such as a reply count. Member functions
  pull each field out when called. Whatever stores the data, often an
  interrupt, only copies bytes, so callers pay only for the fields they
  read. Name the decoded getter after the field, and add `raw_<field>()`
  when the device's own units are useful too.
  `hal::usb::setup_packet` is the model: it keeps the 8 bytes the host
  sent, and `request()`, `value()`, `index()` and `length()` read them.
  Decode when the data arrives only when each reply must be acted on or
  accumulated, such as a safety cutoff or counting encoder wraps, because
  the latest bytes alone lose that history.

  ```cpp
  struct feedback_t
  {
    hal::u32 replies = 0;
    std::array<hal::byte, 7> status_2_reply{};

    hal::microdegrees_per_second speed() const;  // decodes and converts
    hal::i16 raw_speed() const;                  // decodes only
  };
  ```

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

## Demos and applications

- **Demo applications run on every supported chip.** They don't import or
  construct chip-specific drivers (`hal.arm_mcu.stm32f1`,
  `hal::stm32f1::usart`); those go in `demos/platforms/<chip>.cpp` and reach
  the application through the resource list. `hal::cortex_m` functions are
  fine to call directly, since every target is a Cortex-M.
- **Print fixed-width integers with the `<cinttypes>` macros.** Pass each
  value as it is, with the macro for its type. Don't cast it to `unsigned`
  or `long long` to fit `%u` or `%lld`: the casts make every print call
  longer to read.

  ```cpp
  // Not this
  std::printf("servo %u at %lld degrees\n",
              static_cast<unsigned>(id),
              static_cast<long long>(degrees.numerical_value_in(deg)));

  // This
  std::printf("servo %" PRIu8 " at %" PRId64 " degrees\n",
              id,
              degrees.numerical_value_in(deg));
  ```

  - `import std` doesn't bring in macros, so include `<cinttypes>` in the
    global module fragment:

    ```cpp
    module;

    #include <cinttypes>

    module actuator_demos;
    ```

  - Pick the macro for the value's exact type: `PRIu8` for a `hal::u8`,
    `PRIX8` for a `hal::byte` in hex, `PRId64` for a `hal::i64`. Pass an enum
    through `hal::value()` first. Clang rejects a `std::printf()` format that
    doesn't match its argument.
  - The rule against macros is about defining them. These come with the
    standard library.

## Vendor documents

- **Link vendor PDFs, don't commit them.** ST, NXP and Arm don't grant a
  redistribution right. Cite documents by number, revision and section in
  code (for example "RM0008 Rev 21, 9.2.1").
- **Register constants are named for what they are.** This covers the
  register addresses, bit fields and values that a device driver keeps in
  its `.cpp`. (Memory-mapped register maps in platform libraries keep the
  datasheet's names verbatim; see AGENTS.md.)
  - When the datasheet's name explains itself, use it in our style:
    `PWR_MGMT_1` becomes `power_management_1`, `SLEEP` becomes `sleep`,
    `ACCEL_FS_SEL` becomes `accelerometer_full_scale`. Spell out
    abbreviations, as in all names.
  - When it doesn't, name what the register is: `WIA2` (the magnetometer's
    device ID) becomes `magnetometer_device_id`, and `HXL` becomes
    `magnetometer_data`. Describe the register, not what this driver
    happens to use it for.
  - If the name clashes with a member function, add a word that keeps it
    accurate: `sleep_bit` next to `sleep()`, or
    `accelerometer_full_scale_select` next to `accelerometer_full_scale()`.
- **Document register constants briefly.**
  - Above the constants, name the datasheet by number and revision, and
    link it once.
  - Put the register's datasheet name, section and page in a `//` comment
    above each constant, such as `// PWR_MGMT_1 (section 8.4, page 37)`.
    Cite the section and page that describe the register or field, not a
    summary table. The section still finds the register when a reader has
    another revision of the document.
  - When a file cites more than one document, start each citation with the
    document number the header gives, such as
    `// USART_CR1 (RM0008 section 27.6.4, page 821)`.
  - Add more only when the name and value don't say enough, such as the
    first of several data registers, or why a value is chosen. The
    datasheet link above the constants is enough; don't link each page.
  - Put each field's mask directly under its register, and group the
    registers under a heading per bank or per device.
  - These constants are file-local, so Doxygen never shows them. Use `//`,
    not `///`.
- **Explain surprising hardware behavior where the code relies on it.**
  When code depends on something a reader wouldn't guess (a register that
  updates one byte at a time, a conversion time, a reserved bit that must
  be kept, an axis that points the other way), explain it next to that
  code and cite the section and page. When a write sets several bits, list
  what each one does.
  - Page numbers are the PDF's page numbers, for the revision you name.
    Check them against the document; don't guess. `#page=N` opens a PDF
    link at that page.
  - If the vendor doesn't serve the PDF at a stable URL, link the product
    page, and still give the document number, revision, section and page.
- **End the driver's class comment with a link to its datasheet.**

  ```cpp
  // Register names, addresses and fields match the ICM-20948 datasheet,
  // DS-000189 revision 1.3:
  // https://cdn.sparkfun.com/assets/7/f/e/c/d/DS-000189-ICM-20948-v1.3.pdf
  namespace {
  // User bank 0

  // WHO_AM_I (section 8.1, page 36)
  constexpr icm20948_register who_am_i{ .bank = 0, .address = 0x00 };
  // PWR_MGMT_1 (section 8.4, page 37)
  constexpr icm20948_register power_management_1{ .bank = 0, .address = 0x06 };
  // SLEEP (section 8.4, page 37)
  constexpr auto sleep_bit = hal::bit_mask::from<6>();

  // AK09916 magnetometer, at a fixed address once bypass connects it to the
  // host's bus
  constexpr hal::byte magnetometer_address = 0x0C;
  // WIA2 (section 13.1, page 78)
  constexpr hal::byte magnetometer_device_id = 0x01;
  // HXL, the first of six data registers (section 13.3, page 78)
  constexpr hal::byte magnetometer_data = 0x11;
  // CNTL2 (section 13.5, page 79)
  constexpr hal::byte magnetometer_control_2 = 0x31;
  }  // namespace

  hal::magnetometer::read_t icm20948::magnetic_field()
  {
    // ...
    // The AK09916's Y and Z axes point the opposite way to the accelerometer's
    // and gyroscope's (section 15, page 83:
    // https://cdn.sparkfun.com/assets/7/f/e/c/d/DS-000189-ICM-20948-v1.3.pdf#page=83)
    // ...
  }
  ```
