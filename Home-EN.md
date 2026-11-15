<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Home|简体中文]]

# Open Cube OS documentation

Welcome to the documentation center for Open Cube OS - the
from-scratch x86_64 kernel that boots into ring 3 (L0 is a pure
service kernel; the whole user world - the ush shell, the TUI
desktop, the Chinese console, the 8 merged mega-apps - lives in L1
under `ocos/l1apps/`).

Everything here is written against the real tree: command counts,
interface tables and line statistics are machine-generated
(`make api-docs` -> `docs/data/*.json`), and the manual pages cite
the file that implements what they describe.

## Start here

- New to the system: [[Getting-Started-EN|Getting started]]
- The command surface: [[Mega-Apps-EN|The 8 merged mega-apps]]
- Want to build it: [[Developer-Environment-EN|Development environment]]
    then [[Building-from-Source-EN|BUILDING.md]]
- Want to extend it: [[L1-Overview-EN|Ring-3 app development]]
- Architecture questions: [[Architecture-Overview-EN|ARCHITECTURE.md]] then
    the deep dives under [[Architecture-Guide-EN|arch/]]
- Something broke: [[Troubleshooting-Common-EN|Troubleshooting]]
- The merged-app story: 3.0.0-WP-l1apps-merge

## The library

| Section | Contents |
|---------|----------|
| [[User-Manual-EN|manual/]] | User manual: the mega-apps, boot, shell, files, network, TUI, OTA, recovery + all 292 command pages |
| [[Developer-Handbook-EN|dev/]] | Developer handbook: environment, build, QEMU, debugging, tests, PR bar, portability, style |
| [[Architecture-Guide-EN|arch/]] | Architecture deep dives: boot flow, memory, scheduler, interrupts, ring 3, VFS, network, drivers, TUI |
| [[L1-Overview-EN|l1/]] | Ring-3 app development: the surface map, app anatomy, the wizard library, writing apps, service families |
| [[Drivers-Index-EN|drivers/]] | Driver bring-up manuals: 16 families |
| [[Troubleshooting-Index-EN|troubleshooting/]] | Error catalogues and QEMU debugging |
| [[Internals-Index-EN|internals/]] | Subsystem internals: watchdog, klog, health, crash dump, crypto seeding, OTA/A-B |
| [[Release-Index-EN|release/]] | Release engineering: process SOP, versioning, website + wiki sync |

## Quick facts (3.0.0-WP-l1apps-merge)

- 296 shell commands - 284 ring-3 registry apps (the 8 merged
  mega-apps included) + 12 ush built-ins, zero commands in L0
  (`help -a` in the guest)
- 20 SYS_L1SVC service categories / 208 numbered ops
  (INTERFACES.md, l1svc_defs.h)
- 54 syscalls (`ocos/services/sysapi/interface/svc_sysapi_syscall.h`)
- 158,474 lines of original source across 764 files
- Apache 2.0, every file SPDX-tagged
