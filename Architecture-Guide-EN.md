<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Architecture-Guide|简体中文]]

# Architecture deep dives

| Page | What it covers |
|------|----------------|
| [[Architecture-Boot-Flow-EN|boot-flow]] | GRUB -> boot.S -> mb2 -> kmain, the two-stage link |
| [[Architecture-Memory-EN|memory]] | PMM, VMM, heap, growth-by-fault, DMA bounds |
| [[Architecture-Scheduler-EN|scheduler]] | the model, ticks, policy watchdog, signals |
| [[Architecture-Interrupts-EN|interrupts]] | IDT/IST, PIC/LAPIC, the exception path |
| [[Architecture-Ring3-EN|syscall-ring3]] | ABI, ELF loading, processes, ld.so |
| [[Architecture-VFS-EN|vfs]] | the VFS contract + each filesystem's real behaviour |
| [[Architecture-Network-EN|network-stack]] | layer by layer, NIC drivers to TLS/SSH |
| [[Architecture-Driver-Model-EN|driver-model]] | registration surfaces, PCI/USB cores |
| [[Architecture-TUI-EN|tui-engine]] | windows, widgets, desktop, the bridge |
| chinese-layer | font/encoding/IME pieces, both worlds |
| crash-recovery | panic path, IST rationale, posture |
| [[Architecture-OTA-EN|ota-ab]] | slots, flags, the update chain |
