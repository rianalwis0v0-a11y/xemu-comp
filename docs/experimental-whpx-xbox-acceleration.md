# Experimental Xbox CPU acceleration with WHPX

## Goal

Run the Xbox's x86 guest CPU with Windows Hypervisor Platform (WHPX), while
continuing to emulate the Xbox chipset, memory map, interrupts, NV2A, MCPX,
storage, SMC, and controllers in xemu.

This is hardware-assisted virtualization of the guest CPU, **not** host-CPU
passthrough and not removal of the Xbox CPU model. The Xbox machine continues
to expose its Pentium III-compatible CPU contract.

## Current implementation status

- The Xbox machine sets its default CPU model to `pentium3`.
- The QEMU build configuration in this tree has a `whpx` Meson feature option.
- The QEMU target/accelerator matrix includes WHPX for `i386-softmmu` and
  `x86_64-softmmu`.
- The Xbox machine initializes its x86 CPU through the normal QEMU x86 machine
  path; it does not hard-code TCG as its only accelerator.
- WHPX is therefore an optional runtime accelerator when it was enabled in the
  Windows xemu build. TCG remains the portable fallback.

## Requirements

- 64-bit Windows on an x86-64 Intel/AMD host.
- Windows Hypervisor Platform installed and enabled.
- CPU virtualization enabled in firmware.
- A xemu build whose Meson summary reports `WHPX support: YES`.

QEMU documents WHPX support on x86-64 Windows starting with Windows 10 version
2004. Windows 10 build 19045 is newer than that baseline, but the feature still
has to be enabled in Windows and available to the process.

## Build configuration

The Meson option is named `whpx` and defaults to automatic detection on
supported hosts. For an existing Meson build directory, explicitly require
WHPX with:

```powershell
meson configure build -Dwhpx=enabled
```

Replace `build` with the actual build-directory path. This intentionally fails
configuration if the required Windows Hypervisor Platform SDK headers are
missing. A successful configuration must list WHPX support as enabled in the
Meson summary. The normal xemu build command is then used; no Xbox CPU-model
change is required.

## Launch experiment

Try the normal xemu command line with the accelerator option:

```powershell
xemu.exe -accel whpx
```

Keep the normal xemu machine, firmware, disk image, and other launch arguments
unchanged. If the frontend or packaging wrapper does not forward QEMU arguments,
run the equivalent command through the project's normal QEMU launch path rather
than changing the Xbox machine's default accelerator.

To force the portable fallback:

```powershell
xemu.exe -accel tcg
```

Do not use `-cpu host`: the guest CPU must remain the Xbox Pentium III model,
not the host Pentium Gold model.

## Known compatibility risks

WHPX is not yet considered a supported Xbox acceleration mode. QEMU documents
limitations that must be tested against the Xbox machine:

1. Legacy PIC interrupt delivery can fail to wake a guest from HLT on Windows
   10 with WHPX. The Xbox machine has legacy interrupt-controller behavior, so
   boot and interrupt-driven workloads must be tested before relying on WHPX.
2. WHPX's x86 emulation path has limitations for MMIO accesses performed using
   MMX, SSE, or AVX instructions. Xbox device MMIO paths must be audited and
   exercised.
3. Timing, interrupt delivery, DMA, and device synchronization may differ from
   TCG. A successful boot alone is not evidence of game compatibility.

If WHPX fails to initialize, hangs during boot, or fails an interrupt/MMIO test,
switch back to TCG. Do not change the default accelerator until the Xbox
compatibility suite passes on supported Windows hosts.

## Validation checklist

- [ ] Build summary reports WHPX support enabled.
- [ ] xemu starts with `-accel whpx` and reports WHPX as the active accelerator.
- [ ] The guest still sees the Pentium III-compatible Xbox CPU.
- [ ] BIOS/boot ROM execution reaches the dashboard.
- [ ] HLT wake-up and timer/IRQ delivery work.
- [ ] PCI configuration and Xbox MMIO reads/writes work.
- [ ] NV2A DMA/PFIFO/PGRAPH and MCPX/APU activity work.
- [ ] Storage and controller interrupts work.
- [ ] Repeat the same tests under TCG and compare behavior.
- [ ] Measure frame time and CPU utilization; do not claim a speedup without
  repeatable measurements.

## Performance target

A 60 FPS target allows about 16.67 ms per frame. WHPX may reduce CPU translation
overhead, but it does not accelerate NV2A rendering automatically and is not a
guarantee of 60 FPS. Profile CPU execution, device emulation, GPU submission,
synchronization, and frame pacing separately.
