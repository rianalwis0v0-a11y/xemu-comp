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

## Select the accelerator in xemu

The fork now has a persisted setting in `xemu.toml`. Add the following key
to the existing `[sys]` section (do not create a second `[sys]` table):

```toml
cpu_accel = "auto" # QEMU's normal default (TCG on this build)
```

For WHPX on Windows, change the value to:

```toml
cpu_accel = "whpx"
```

For a forced software fallback, set it to:

```toml
cpu_accel = "tcg"
```

For a one-time launch override on Windows, use:

```powershell
xemu.exe --ncpuemu
```

This flag removes itself before QEMU argument parsing and forces
`-accel whpx,kernel-irqchip=off`, bypassing QEMU's software TCG CPU backend.
The guest CPU is still executed; WHPX uses Windows hardware virtualization
rather than eliminating CPU execution or passing the host CPU model through.
The flag fails on non-Windows builds and rejects conflicting explicit QEMU
accelerator options. It takes precedence over the saved `cpu_accel` setting.

The xemu frontend translates WHPX to
`-accel whpx,kernel-irqchip=off`. Disabling the hypervisor irqchip keeps
interrupt-controller emulation in QEMU, which is the conservative path for the
Xbox's legacy PIC/APIC wiring and avoids relying on Windows 10's problematic
hypervisor PIC wake-up behavior.

An explicit QEMU command-line `-accel` or `-machine accel=...` argument
overrides the saved setting. The xemu-specific `--ncpuemu` flag is a separate
explicit request for WHPX and rejects conflicting QEMU accelerator arguments.
The setting defaults to `auto`, so existing configurations continue to use
QEMU's normal default unless the user opts in.

Do not use `-cpu host`: the guest CPU must remain the Xbox Pentium III model,
not the host Pentium Gold model.

## Known compatibility risks

WHPX is not yet considered a supported Xbox acceleration mode. QEMU documents
limitations that must be tested against the Xbox machine:

1. The QEMU 10.2 WHPX backend in this fork enables the hypervisor irqchip by
   default. The xemu setting explicitly disables it, leaving interrupt
   controllers in QEMU. This is a compatibility mitigation, not proof that all
   Xbox interrupt paths work under WHPX.
2. WHPX's x86 emulation path has limitations for MMIO accesses performed using
   MMX, SSE, or AVX instructions. Xbox device MMIO paths must be audited and
   exercised.
3. Timing, interrupt delivery, DMA, and device synchronization may differ from
   TCG. A successful boot alone is not evidence of game compatibility.

If WHPX fails to initialize, hangs during boot, or fails an interrupt/MMIO test,
switch back to TCG. Do not change the default accelerator until the Xbox
compatibility suite passes on supported Windows hosts.

## Validation checklist

- [ ] Windows x86_64 CI build configures with `-Dwhpx=enabled`.
- [ ] Build summary reports WHPX support enabled.
- [ ] The saved `sys.cpu_accel` setting is parsed and passed to QEMU.
- [ ] Explicit command-line accelerator options take precedence.
- [ ] xemu starts with `sys.cpu_accel = "whpx"` and reports WHPX as operational.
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
