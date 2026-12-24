<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Release-Index|简体中文]]

# Release engineering

| Page | What it covers |
|------|----------------|
| build-reference | every Makefile target, variable, macro and .mk include |
| guard-scripts | check_deps / check_bss / registry gate and friends |
| ci-gates | the CI steps, hard assertions and the 12-point release chain |
| tool-inventory | all 117 tools/ files, one line each |
| [[Release-Process-EN|process]] | the release SOP, gates and all |
| [[Versioning-EN|versioning]] | stage names, build numbers, promises |
| release-notes-template | the mandatory note shape |
| website-update | update_website.sh mechanics |
| wiki-sync | sync_wiki.sh mechanics |
| wp04-l1-migration | the one-command-per-app migration record |

## Release notes

- 3.0.0-WP-severe-fix-and-closure（最新）
- 3.0.0-WP-boot-stack-vmware-and-nak-rebase
- 3.0.0-WP-runtime-hardening-and-experience-rebase
- 3.0.0-WP-tui-input-encoding-hardening - the TUI input and
  encoding hardening: the OCIRE space fix, the cross-write UTF-8
  TTY, the serial direction verdict, the VMware triple-fault fix,
  the TUI entry hiding, the three-chain sweep
- 3.0.0-WP08-driver-framework - the driver framework: metadata, device tree, power hooks,
  hotplug events, failure isolation, deterministic order, the
  drv/dev diagnostics
- 3.0.0-WP-l1apps-merge - the 8 merged
  mega-apps + the documentation rewrite
- 3.0.0-WP06g3 - the g3 era
- 3.0.0-WP06g2 - the g2 era
