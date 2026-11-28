# KernelSU Next — Built-in Kernel for POCO X3 Pro (vayu)

Linux 4.14.355-Helios with KernelSU Next v3.4.0-legacy (33294) compiled into the kernel (built-in, manual hook), for Project Infinity X 2.9 (Android 15). Status on my device: Working — BUILT-IN (LEGACY).

## Downloads
See the Releases page for the boot images (patched + stock rollback), with SHA-256 hashes in the release notes.

## Sources
- Base kernel: https://github.com/tejas101k/kernel_xiaomi_vayu — branch fifteen
- KernelSU Next: https://github.com/KernelSU-Next/KernelSU-Next — tag v3.4.0-legacy

Changes on top of the base: CONFIG_KSU=y + CONFIG_KSU_MANUAL_HOOK=y, the four manual hook points (fs/stat.c, drivers/input/input.c, kernel/reboot.c, kernel/sys.c), release string locked to stock, and small compile fixes.

## Notes
- For vayu running Project Infinity X 2.9 ONLY.
- Keep the KernelSU Next manager at v3.4.0 (33294). Never accept the update to v3.4.2 — it dropped the manual hook and needs kernel 4.19+.

Built and verified on my own device at Flashouse Labs, Jakarta.
