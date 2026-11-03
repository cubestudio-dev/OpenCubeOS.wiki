<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Home|简体中文]]

# Open Cube OS documentation

Welcome to the documentation center for Open Cube OS - the
from-scratch x86_64 kernel that boots into ring 3 (L0 is a pure
service kernel; the whole user world - the ush shell, the TUI
desktop, the Chinese console - lives in L1 under `src/L1/`).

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
- The 3.0.0 story: WP-04 L1 migration record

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

## Quick facts (3.0.0-WP06c)

- 285 shell commands - 274 ring-3 registry apps + 11 ush built-ins,
  zero commands in L0 (`help -a` in the guest)
- 20 SYS_L1SVC service categories / 190 numbered entries
  (INTERFACES.md, l1svc_defs.h)
- 54 syscalls (`src/L0/services/sysapi/core_syscall.h`)
- 128,890 lines of original source across 624 files
- Apache 2.0, every file SPDX-tagged
