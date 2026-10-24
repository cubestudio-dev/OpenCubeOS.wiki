<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Home|简体中文]]

# Open Cube OS documentation

Welcome to the documentation center for Open Cube OS - the
from-scratch x86_64 kernel with the `oc>` recovery shell.

Everything here is written against the real tree: command counts,
interface tables and line statistics are machine-generated
(`make api-docs` -> `docs/data/*.json`), and the manual pages cite
the file that implements what they describe.

## Start here

- New to the system: [[Getting-Started-EN|Getting started]]
- Want to build it: [[Developer-Environment-EN|Development environment]]
    then [[Building-from-Source-EN|BUILDING.md]]
- Want to extend it: [[L1-Overview-EN|L1 extension overview]]
- Architecture questions: [[Architecture-Overview-EN|ARCHITECTURE.md]] then
    the deep dives under [[Architecture-Guide-EN|arch/]]
- Something broke: [[Troubleshooting-Common-EN|Troubleshooting]]

## The library

| Section | Contents |
|---------|----------|
| [[User-Manual-EN|manual/]] | User manual: boot, shell, files, network, TUI, OTA, recovery + all 233 command pages |
| [[Developer-Handbook-EN|dev/]] | Developer handbook: environment, build, QEMU, debugging, tests, PR bar, portability, style |
| [[Architecture-Guide-EN|arch/]] | Architecture deep dives: boot flow, memory, scheduler, interrupts, ring 3, VFS, network, drivers, TUI |
| [[L1-Overview-EN|l1/]] | L1 extension guide: the surface, driver families, writing modules, the solib loader |
| [[Drivers-Index-EN|drivers/]] | Driver bring-up manuals: 16 families |
| [[Troubleshooting-Index-EN|troubleshooting/]] | Error catalogues and QEMU debugging |
| [[Internals-Index-EN|internals/]] | Subsystem internals: watchdog, klog, health, crash dump, crypto seeding, OTA/A-B |
| [[Release-Index-EN|release/]] | Release engineering: process SOP, versioning, website + wiki sync |

## Quick facts

- 233 shell commands (`help -a` in the guest)
- 162 numbered L1 extension interfaces (INTERFACES.md)
- 53 syscalls (`kernel/core/core_syscall.h`)
- 140,672 lines of original source
- Apache 2.0, every file SPDX-tagged
