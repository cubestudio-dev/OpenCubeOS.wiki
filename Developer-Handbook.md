<!-- SPDX-License-Identifier: Apache-2.0 -->
> 语言：简体中文 ｜ [[Developer-Handbook-EN|English]]

# 开发者手册

从一台全新机器到合入 PR —— 3.0.0 树（ocos/ 服务内核、
316 个 ring-3 程序、8 个已合并的 mega 应用）。

| 页面 | 内容 |
|------|------|
| [[Developer-Environment|environment]] | 工具链契约、依赖门禁、免 root 独立目录安装、目录布局 |
| [[Build-System|build]] | 目标、隐藏变量、-D 宏、0x400000 窗口与 -Os/-O0 覆盖、两阶段链接、确定性 |
| interface-dictionary | L1SVC 接口面：协议规则 + 全部 20 个类别 / 239 个 op |
| syscall-reference | int 0x80 ABI、全部 54 个系统调用、SYS_L1SVC 细节 |
| data-structures | 内核结构体原文 + 谁在何时读写它们 |
| call-chains | execve、L1SVC、网络 RX、块设备 IO、崩溃、OTA —— 六次解剖 |
| writing-services | OC_SERVICE_DECL 逐步讲解（echo 示例）+ OC_DRIVER_DECL |
| debug-handbook | 完整调试手册：串口、klog、崩溃转储、静默失败 |
| debug-interfaces | 119 个测试程序与探针、诊断深度、隐藏开关 |
| [[Debugging|debugging]] | 调试页面的简短入口 |
| [[QEMU-Testing|qemu-testing]] | 交互式 + 自动化运行、QEMU 勘误、sendkey、OVMF |
| [[Host-Tests|host-tests]] | `make test` 测试套件 |
| [[E2E-Suites|e2e-suites]] | 深度门禁：回归 31/31、SSH 5/5、HTTPS 8/8、mega 应用冒烟 |
| [[PR-Workflow|pr-workflow]] | PR 门槛，按顺序 |
| [[Portability|portability]] | 更严格工具链的类别 + 编译开关契约 |
| [[Coding-Style|coding-style]] | C、汇编、命名、限额纪律 |
| naming-nak | NAK 命名规范：文件、符号、工作包、发行，以及问题命名（`WP-…-P<等级>-<编号>-<简述>-<状态>`）、状态词表、问题台账 |
| ocire | 独立恢复内核（第二个 L0） |

## 各部分位置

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

应用侧指南（程序如何编写、L1SVC 接口面、
向导库）有它自己的索引：
../l1/index.md。子系统内部机制（klog、
崩溃转储、健康、看门狗、加密、OTA/A-B、OCIRE 嵌入）
位于 [[Internals-Index|../internals/index.md]]。
