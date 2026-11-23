<!-- SPDX-License-Identifier: Apache-2.0 -->
> Language: English ｜ [[Internals-Index|简体中文]]

# Subsystem internals

The deep dives behind the developer handbook
([[Developer-Handbook-EN|../dev/index.md]]) - mechanisms, verbatim
structures, and the trigger -> processing -> impact contracts of
each subsystem.

| Page | What it covers |
|------|----------------|
| [[Internals-Klog-EN|klog]] | the 1024-entry ring, 5 levels, 4 channels, emit hook, /var/log/kernel.log + 1 MiB rotation x3, dmesg/logcat/logctl |
| [[Internals-Crash-Dump-EN|crash-dump]] | the panic sequence, OCDUMP01 format, the 22-u64 register snapshot, the 32-slot crashlog ring, IST discipline, the boot-state relay |
| [[Internals-Health-EN|health]] | the 1 s five-dimension sampler, 3 deduplicated alarm bits, the alarm-to-watchdog feed |
| [[Internals-Watchdog-EN|watchdog]] | the 15 s soft watchdog, the 8 policy slots, WDAT + Intel TCO, the 6300ESB boot-state relay, the dual-arm rule |
| [[Internals-Crypto-EN|drbg-crypto]] | HMAC_DRBG (SP 800-90A) seeding, the primitive families, the embedded root CA store, cryptotest/dhtest |
| [[Internals-OTA-AB-EN|ota-ab]] | the A/B slot layout, boot-flag semantics, the 16-op table, the install/rollback/verify chain |
| ocembed-guard | the OCIRE embed: mailbox state machine, log ring, guard process, whole-disk write protection, the injected log agent |

Related deep pages under `docs/dev/`:
data-structures.md (the verbatim
structure collection),
call-chains.md (six path dissections),
interface-dictionary.md (all
208 L1SVC ops). Architecture overview:
[[Architecture-Overview-EN|../root/ARCHITECTURE.md]].
