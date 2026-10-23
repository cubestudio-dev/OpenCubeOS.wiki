<!-- SPDX-License-Identifier: Apache-2.0 -->
> 语言：简体中文 ｜ [[Architecture-Guide-EN|English]]

# 架构深度解析

| 页面 | 内容概要 |
|------|----------|
| boot-flow | GRUB -> boot.S -> mb2 -> kmain，两阶段链接 |
| memory | PMM、VMM、堆、按缺页增长、DMA 边界 |
| scheduler | 模型、节拍、策略看门狗、信号 |
| interrupts | IDT/IST、PIC/LAPIC、异常处理路径 |
| syscall-ring3 | ABI、ELF 加载、进程、ld.so |
| vfs | VFS 契约 + 各文件系统的实际行为 |
| network-stack | 分层架构，从网卡驱动到 TLS/SSH |
| driver-model | 注册接口面、PCI/USB 核心 |
| tui-engine | 窗口、控件、桌面、桥接 |
| chinese-layer | 字体/编码/IME 组件，兼顾两种环境 |
| crash-recovery | panic 路径、IST 设计原理、姿态 |
| ota-ab | 槽位、标志位、更新链 |
