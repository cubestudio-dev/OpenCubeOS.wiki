<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Architecture-Guide|简体中文]]

# Architecture deep dives

| Page | What it covers |
|------|----------------|
| system-map | the four components (OCBL/OCSE/OCOS/OCIRE), version chain, physical memory contract, boot modes, A/B |
| tree-map | every directory of the tree: what is inside and why it exists |
| hidden-mechanisms | the twelve load-bearing behaviors that span files and components |
| private-headers | the `ocos/interface/` ring-3 API contract, header by header |
| [[Architecture-Boot-Flow-EN|boot-flow]] | OCBL stage1 -> core -> scanner -> menu -> mb2 handoff -> kmain |
| [[Architecture-Memory-EN|memory]] | PMM, VMM, heap, growth-by-fault, DMA bounds, the identity window |
| [[Architecture-Scheduler-EN|scheduler]] | task_t, priorities, round-robin, the context switch |
| [[Architecture-Interrupts-EN|interrupts]] | IDT/GDT/TSS, IST discipline, PIC/LAPIC/MSI, the exception path |
| [[Architecture-Ring3-EN|syscall-ring3]] | int 0x80 ABI, the 54-syscall table, SYS_L1SVC, kcap |
| [[Architecture-VFS-EN|vfs]] | the VFS contract + each filesystem's real behaviour |
| [[Architecture-Network-EN|network-stack]] | layer by layer, NIC polling to CUBIC/SACK, TLS and SSH |
| [[Architecture-Driver-Model-EN|driver-model]] | OC_DRIVER_DECL registration, family ops, probe order |
| [[Architecture-TUI-EN|tui-engine]] | the desktop, the pages, and why they bypass kcap |
| chinese-layer | encoding, font generation, the system IME session protocol |
| crash-recovery | panic path, OCDUMP01, crashlog ring, watchdogs, the OCIRE takeover |
| [[Architecture-OTA-EN|ota-ab]] | slots, flags, the update chain, the 8-step install, rollback |
