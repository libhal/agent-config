---
name: cortex-m-testing
description: How to run and check libhal code on Cortex-M hardware (STM32F103 boards) and in QEMU, read registers, count cycles, and self-test peripheral inputs without wiring. Use when flashing a demo, verifying a driver on a board, or benchmarking code on a microcontroller.
---

# Testing on Cortex-M hardware and QEMU

Report exactly what was checked. "Verified by reading GPIOC_CRH" is not
"measured on a scope". Say when something was only built, only host-tested,
or not tested on hardware.

## Before you flash

- Ask which board and port to use if more than one is attached. Never guess
  a serial port or probe; flashing the wrong chip is easy.
- Build the demo for the right part (`-pr:h hal/mcu/stm32f103c8`) and flash
  the `.bin` or `.elf` from that build.

## Flashing an STM32F1

**Over the serial bootloader** with
[stm32loader](https://github.com/florisla/stm32loader):

```sh
stm32loader -e -w -v -B -p <serial port> <demo>.bin
```

- It often fails the first time ("Can't init into bootloader"). Retry once.
- On boards that wire RTS to BOOT0 and DTR to reset, start the application
  by opening the port with RTS deasserted (pyserial `rts=False`) and pulsing
  DTR for 0.1 s. RTS asserted keeps the chip in the bootloader.
- On these boards the same port is usually the USART1 console (115200 baud).

**Over SWD** with [pyOCD](https://pyocd.io):

- Install the device pack (`pyocd pack install stm32f103c8`) and always pass
  the probe and target: `pyocd flash -u <probe UID> -t stm32f103c8 <elf>`.
- **End every pyOCD session by clearing C_DEBUGEN:**
  `pyocd commander -u <UID> -t stm32f103c8 -c "write32 0xE000EDF0 0xA05F0000"`,
  or power-cycle. DHCSR.C_DEBUGEN survives a reset, so libhal's semihosting
  hook thinks a debugger is attached, and the program halts at its first
  `bkpt 0xAB` before `main()`. It looks dead and prints nothing.
- pyOCD's resume command is `go`.

## Checking registers from the program

The quickest hardware check is to have a scratch application read the
registers the driver set and print them over the console, for example
GPIOx_CRL/CRH (mode and configuration) and ODR/IDR (levels). Compare
against the reference manual's bit fields. Keep scratch applications out of
commits.

**Self-testing inputs without wiring (STM32F1):** a pin configured as a GPIO
output still feeds peripheral inputs through its input path. Construct the
input driver (encoder, capture), then take its pins over as outputs in
CRL/CRH and toggle them. Start at the idle level (high with pull-ups), or
the takeover itself counts as edges.

## Counting cycles

- Enable the DWT cycle counter: set bit 24 of DEMCR (`0xE000EDFC`), set bit
  0 of DWT_CTRL (`0xE0001000`), read DWT_CYCCNT at `0xE0001004`.
- Compare at 0 flash wait states (8 MHz HSI on an STM32F1). At higher clocks
  with wait states, the result depends on code layout.
- Store results in a RAM struct behind a magic word and read them after the
  run, rather than printing from the measured code.

## QEMU

`qemu-system-arm -M netduino2` (STM32F205, Cortex-M3) boots images linked
for the stm32f103c8, as long as nothing touches STM32F1-only peripherals:
waits on RCC flags hang.

- **No console output by default.** libhal's semihosting hook checks
  DHCSR, which QEMU doesn't set, so picolibc's stdio prints nothing. Use
  semihosting calls directly (`bkpt 0xAB`: SYS_WRITEC `0x03`, SYS_EXIT
  `0x18` with `r1 = 0x20026`).
- Pass `-semihosting-config enable=on,target=native` (add `,arg=...` for
  command-line arguments, read with SYS_GET_CMDLINE `0x15`).
- QEMU ignores SIGALRM. Run it in the background and kill it after a
  timeout.
- Debug with `-s -S` and `gdb -ex "target remote :1234"`.
- QEMU doesn't emulate DWT. For deterministic instruction counts, use a
  TCG plugin that counts instructions between two marker functions.

## Logic analyzers

Cheap Saleae-compatible analyzers work with `sigrok-cli` (`fx2lafw`
driver), not Saleae's Logic 2. Confirm the channel wiring with the person
before the first capture. Use one for what register reads can't show:
absolute frequency against an independent clock, glitches between periods,
and edge jitter.
