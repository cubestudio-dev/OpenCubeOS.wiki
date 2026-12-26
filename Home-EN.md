<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Home|简体中文]]

# Open Cube OS documentation

Welcome to the documentation center for Open Cube OS - the
from-scratch x86_64 kernel that boots into ring 3 (L0 is a pure
service kernel; the whole user world - the ush shell, the editor, the
Chinese console, the 8 merged mega-apps - lives in L1 under `ocos/l1apps/`;
the TUI desktop family is built only with `CONFIG_TUI=y`).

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
- Every command, including the hidden ones:
    Function dictionary then
    Hidden commands & test stubs
- Every error the system can emit: Error codes
    then the full error catalog
- The whole picture, hidden corners included:
    System map, tree map,
    hidden mechanisms
- Every interface: L1SVC dictionary (239 ops),
    syscall reference (54),
    kernel data structures
- The merged-app story: 3.0.0-WP-l1apps-merge; the driver framework: 3.0.0-WP08-driver-framework

## The library

| Section | Contents |
|---------|----------|
| [[User-Manual-EN|manual/]] | User manual: the mega-apps, boot, shell, files, network, TUI, OTA, recovery, the function dictionary (327 commands), hidden commands & test stubs + all command pages |
| [[Developer-Handbook-EN|dev/]] | Developer handbook: environment, build, the L1SVC interface dictionary (239 ops), syscall reference, data structures, call chains, debug handbook, hidden debug interfaces, writing services, QEMU, tests, PR bar |
| [[Architecture-Guide-EN|arch/]] | System anatomy: the system map, the full repository tree map, hidden mechanisms, private headers + deep dives: boot flow, memory, scheduler, interrupts, ring 3, VFS, network, drivers, TUI |
| [[L1-Overview-EN|l1/]] | Ring-3 app development: the surface map, app anatomy, the wizard library, writing apps, service families |
| [[Drivers-Index-EN|drivers/]] | Driver bring-up manuals: 15 hardware topics |
| [[Troubleshooting-Index-EN|troubleshooting/]] | Error library: 61 errno codes + panics, the all-subsystem error catalog, silent failures, boot/network/storage/QEMU guides |
| [[Internals-Index-EN|internals/]] | Subsystem internals: watchdog, klog, health, crash dump, crypto seeding, OTA/A-B, the OCIRE guard channel |
| [[Release-Index-EN|release/]] | Maintainer guide: build system reference, guard scripts, CI gates, tool inventory (117), process SOP, versioning, website + wiki sync |

## Quick facts (3.0.0-WP08-driver-framework)

- 327 distinct shell commands - 316 ring-3 registry apps (the 8 merged
  mega-apps included) + 12 ush built-ins (`help` is both and is
  counted once), zero commands in L0 (`help -a` in the guest)
- 20 SYS_L1SVC service categories / 239 numbered ops
  (INTERFACES.md, svc_sysapi_l1svc.h)
- 54 syscalls (`ocos/services/sysapi/interface/svc_sysapi_syscall.h`)
- 42 drivers declared through `OC_DRIVER_DECL` in six hardware
  families plus one placeholder, on the WP-08 driver framework
  (metadata, device tree, power hooks, hotplug, failure
  isolation, deterministic init order)
- 195,834 lines of original source across 896 files (`make api-docs` caliber)
- Apache 2.0, every file SPDX-tagged
