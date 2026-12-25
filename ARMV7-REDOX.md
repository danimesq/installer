# Redox ARMv7 installer porting notes

This document tracks the installer work required to produce Redox ARMv7 images,
initially for the Allwinner H3 / Cortex-A7 Orange Pi One.

## Existing target-selection gap

The current `get_target()` function honors the `TARGET` environment variable,
but its fallback is inferred from the architecture of the machine compiling
the installer. The fallback recognizes AArch64, x86, and RISC-V; other hosts
fall back to x86_64. An x86_64 host building an ARMv7 image must therefore pass
the intended target explicitly, and the installer should keep host architecture
separate from output-image architecture.

The current `bootloader_efi_name()` mapping does not include an ARMv7 target.
The generic whole-disk path also creates a BIOS/EFI/RedoxFS GPT layout, which
must not be assumed to match the Allwinner H3 Sunxi SD-card boot layout.

## Porting and validation checklist

- Make output-target selection explicit and independent of the installer's
  host architecture.
- Resolve ARMv7 packages and bootloader artifacts from the ARMv7 repository.
- Add or select an image backend appropriate for the H3/Sunxi SD-card boot
  contract, including the required bootloader placement and partition layout.
- Keep UEFI handling separate and optional unless the selected H3 firmware path
  actually provides the required UEFI environment.
- Verify RedoxFS creation, package installation, configuration files, and
  bootloader/image output from an x86_64 host.
- Boot the generated image in the QEMU H3/Cortex-A7 environment, then validate
  the same image path on a physical Orange Pi One.

## Status

**The installer does not yet establish a complete Orange Pi One ARMv7 image
path.** Target detection, package selection, and board-specific boot-image
generation must be validated independently.
