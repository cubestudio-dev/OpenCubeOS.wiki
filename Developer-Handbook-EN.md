<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Developer-Handbook|简体中文]]

# Developer handbook

From a fresh machine to merged PRs - the 3.0.0 tree (the ocos/
service kernel, 316 ring-3 programs, the 8 merged mega-apps).

| Page | What it covers |
|------|----------------|
| [[Developer-Environment-EN|environment]] | toolchain contract, dependency gates, no-root sandbox, layout |
| [[Build-System-EN|build]] | targets, hidden variables, -D macros, the 0x400000 window and -Os/-O0 overrides, two-stage link, determinism |
| interface-dictionary | the L1SVC surface: protocol rules + all 20 categories / 239 ops |
| syscall-reference | int 0x80 ABI, all 54 syscalls, SYS_L1SVC details |
| data-structures | kernel structures verbatim + who reads/writes them when |
| call-chains | execve, L1SVC, network RX, block IO, crash, OTA - six dissections |
| writing-services | OC_SERVICE_DECL walkthrough (echo example) + OC_DRIVER_DECL |
| debug-handbook | the full debug compendium: serial, klog, crash dumps, silent failures |
| debug-interfaces | the 119 test programs and probes, diag depth, hidden flags |
| [[Debugging-EN|debugging]] | the short entry point into the debug pages |
| [[QEMU-Testing-EN|qemu-testing]] | interactive + automated runs, QEMU errata, sendkey, OVMF |
| [[Host-Tests-EN|host-tests]] | the `make test` harnesses |
| [[E2E-Suites-EN|e2e-suites]] | the deep gates: regression 31/31, SSH 5/5, HTTPS 8/8, mega-app smoke |
| [[PR-Workflow-EN|pr-workflow]] | the PR bar, in order |
| [[Portability-EN|portability]] | the stricter-toolchain classes + flag contract |
| [[Coding-Style-EN|coding-style]] | C, assembly, naming, limits discipline |
| naming-nak | the NAK naming conventions: files, symbols, packages, releases, and the issue naming (`WP-…-P<level>-<number>-<slug>-<status>`), the status vocabulary, the issue ledger |
| ocire | the independent recovery kernel (second L0) |

## Where things are

```
ocos/kernel/       L0 core (boot, sched, mm, usermode)
ocos/services/     one folder per service facet (block, net, ...)
ocos/drivers/      one folder per hardware class
ocos/interface/    the ring-3 headers (l1_lib, l1svc_ops, i18n,
                   wizard_lib, fs_lib, editor_core)
ocos/l1apps/       one command = one app = one folder (316 programs)
ocire/             the independent recovery kernel
tools/             build / test / docs generators
docs/              this documentation (en + zh mirror)
```

The app-side guide (how programs are written, the L1SVC surface,
the wizard library) has its own index:
../l1/index.md. Subsystem internals (klog,
crash dumps, health, watchdog, crypto, OTA/A-B, the OCIRE embed)
live under [[Internals-Index-EN|../internals/index.md]].
