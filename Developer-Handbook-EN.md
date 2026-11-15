<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Developer-Handbook|简体中文]]

# Developer handbook

From a fresh machine to merged PRs - the 3.0.0 tree (the ocos/
service kernel, 284 ring-3 programs, the 8 merged mega-apps).

| Page | What it covers |
|------|----------------|
| [[Developer-Environment-EN|environment]] | requirements, layout, QEMU recipes |
| [[Build-System-EN|build]] | targets, the compile cache, determinism, cross builds |
| [[QEMU-Testing-EN|qemu-testing]] | interactive + automated runs, device matrix |
| [[Debugging-EN|debugging]] | boot-log method, panic path, gdb, host tests |
| [[Host-Tests-EN|host-tests]] | the `make test` harnesses |
| [[E2E-Suites-EN|e2e-suites]] | the deep gates: regression 31/31, SSH 5/5, HTTPS 8/8, mega-app smoke |
| [[PR-Workflow-EN|pr-workflow]] | the PR bar, in order |
| [[Portability-EN|portability]] | the stricter-toolchain classes + flag contract |
| [[Coding-Style-EN|coding-style]] | C, assembly, naming, limits discipline |
| ocire | the independent recovery kernel (second L0) |

## Where things are

```
ocos/kernel/       L0 core (boot, sched, mm, usermode)
ocos/services/     one folder per service facet (block, net, ...)
ocos/drivers/      one folder per hardware class
ocos/interface/    the ring-3 headers (l1_lib, l1svc_ops, i18n,
                   wizard_lib, fs_lib, editor_core)
ocos/l1apps/       one command = one app = one folder (284 programs)
ocire/             the independent recovery kernel
tools/             build / test / docs generators
docs/              this documentation (en + zh mirror)
```

The app-side guide (how programs are written, the L1SVC surface,
the wizard library) has its own index:
../l1/index.md.
