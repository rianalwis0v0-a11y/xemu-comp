# Lightweight graphics profile

This profile targets systems with an integrated GPU and limited graphics-driver
support. It keeps the existing Xbox hardware compatibility model and selects
xemu's OpenGL NV2A renderer rather than requiring Vulkan.

## Recommended settings

In xemu's settings, use:

- **Display renderer:** OpenGL
- **Surface scale:** 1x
- **VSync:** Off only if presentation pacing is a bottleneck; enable it again if
  tearing is distracting.
- **Shader cache:** Enabled
- **Texture filtering:** Linear for the default balance; nearest can be tested
  if a title is unusually slow.

OpenGL is already the default renderer in this fork's configuration schema.
The NV2A renderer-selection code also prefers OpenGL when it is available, then
Vulkan, then the null renderer. Selecting OpenGL explicitly avoids attempting
the Vulkan path on drivers that do not provide usable Vulkan support.

## What this profile does not do

This is a compatibility/performance configuration, not a new GPU translation
backend. The current OpenGL renderer still implements the emulated NV2A device;
it does not forward Xbox CPU instructions directly to the host CPU, and it
does not eliminate CPU/device emulation.

Do not disable the NV2A device or skip guest CPU execution: Xbox titles depend
on the Xbox memory map, interrupt behavior, DMA/PFIFO/PGRAPH command handling,
and kernel environment.

## Lightweight implementation roadmap

1. Keep OpenGL as the low-end compatibility renderer and retain Vulkan as an
   optional renderer for supported systems.
2. Measure CPU frame time, GPU frame time, and guest stalls before changing
   synchronization or batching behavior.
3. Profile avoidable VRAM uploads/readbacks and shader compilation stalls.
4. Add bounded, configurable cache limits only after measuring memory use.
5. Preserve the existing renderer as a fallback for any future optimized path.

## Hardware note

Intel UHD 610 systems should start with OpenGL. Actual performance and required
OpenGL extensions depend on the installed Intel graphics driver and operating
system; this profile does not guarantee a particular frame rate.
