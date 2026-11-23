<!-- SPDX-License-Identifier: Apache-2.0 -->
> 语言：简体中文 ｜ [[Architecture-Guide-EN|English]]

# 架构深度解析

| 页面 | 内容概要 |
|------|----------|
| system-map | 四个组件（OCBL/OCSE/OCOS/OCIRE）、版本链、物理内存契约、引导模式、A/B |
| tree-map | 目录树的每个目录：里面有什么、为何存在 |
| hidden-mechanisms | 横跨文件与组件的十二条承重行为 |
| private-headers | 逐头文件讲解 `ocos/interface/` 的 ring 3 API 契约 |
| [[Architecture-Boot-Flow|boot-flow]] | OCBL stage1 -> core -> 扫描器 -> 菜单 -> mb2 交接 -> kmain |
| [[Architecture-Memory|memory]] | PMM、VMM、堆、按缺页增长、DMA 边界、恒等窗口 |
| [[Architecture-Scheduler|scheduler]] | task_t、优先级、轮转、上下文切换 |
| [[Architecture-Interrupts|interrupts]] | IDT/GDT/TSS、IST 纪律、PIC/LAPIC/MSI、异常路径 |
| [[Architecture-Ring3|syscall-ring3]] | int 0x80 ABI、54 个系统调用的表、SYS_L1SVC、kcap |
| [[Architecture-VFS|vfs]] | VFS 契约 + 各文件系统的真实行为 |
| [[Architecture-Network|network-stack]] | 逐层剖析，从网卡轮询到 CUBIC/SACK，再到 TLS 与 SSH |
| [[Architecture-Driver-Model|driver-model]] | OC_DRIVER_DECL 注册、家族 ops、探测顺序 |
| [[Architecture-TUI|tui-engine]] | 桌面、各页面，以及它们为何绕开 kcap |
| chinese-layer | 编码、字体生成、系统 IME 会话协议 |
| crash-recovery | panic 路径、OCDUMP01、crashlog 环、看门狗、OCIRE 接管 |
| [[Architecture-OTA|ota-ab]] | 槽位、标志、更新链、8 步安装、回滚 |
