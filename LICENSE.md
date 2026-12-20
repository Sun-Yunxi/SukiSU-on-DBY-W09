# 许可声明（分层许可 / Layered License）

本仓库采用分层许可（方案 B），按代码来源分别适用不同许可；使用、修改或再分发时请按对应部分遵守相应条款。

## 1. 内核衍生部分 —— GPL-2.0-only

适用范围：

- `kernel/`：华为官方 `DBY-W09_HarmonyOS4.0.0` 开源源码树（Linux 4.19.157，kona 平台），按 `GPL-2.0-only WITH Linux-syscall-note` 发布（见 `kernel/COPYING`、`upstream/NOTICE.html`）。
- `patches/` 中修改内核树的补丁（`00-base/`、`10-kernel/`、`20-susfs/`、`30-ksu/`、`40-version/`、`50-selinux-setenforce/` 中面向内核的补丁）。
- `config/` 下的内核构建配置。

上述部分按 **GPL-2.0-only** 提供。分发修改后的内核二进制时，须按 GPLv2 要求向接收者提供完整、可编译的对应源代码及修改说明。

## 2. 本仓库原创独立部分 —— GPL-3.0-only

适用范围：

- `README.md`（原创说明部分，末尾免责声明按其自身条款理解）
- `metadata_VERSIONS.txt`
- `patches/50-selinux-setenforce/README.md`
- `LICENSE.md`（本文件）
- 后续新增的独立脚本、工具或文档（不修改内核、可单独使用者）

上述部分按 **GPL-3.0-only** 提供。若某个独立文件头另行声明 MIT 或其他许可，以该文件头声明为准。

## 3. 上游独立组件 —— 保留各自原始许可

| 组件 | 许可 | 说明 |
| --- | --- | --- |
| Linux kernel / 华为 DBY-W09 内核源码 | GPL-2.0-only WITH Linux-syscall-note | 见 `kernel/COPYING`、`upstream/NOTICE.html` |
| SukiSU Nova 内核侧 | GPL-2.0-only | 见其 `kernel/LICENSE` 及源文件 SPDX 标识 |
| SukiSU Nova 管理器及仓库其他部分 | GPL-3.0 | 见其仓库根 `LICENSE` |
| KernelSU | GPL-2.0 | 上游项目许可 |
| SUSFS / susfs4ksu | GPL-3.0 | 见其仓库 `LICENSE` |

## 4. 非官方声明

本项目为个人第三方开发与源码整理：

- 与华为技术有限公司及其关联公司**无任何隶属、合作、授权或认可关系**；HarmonyOS、MatePad、DBY-W09 等名称与商标归华为技术有限公司所有。
- 与 KernelSU、SukiSU Nova、SUSFS 等上游项目的官方开发者/团队**无隶属、合作或官方背书关系**，相关名称与商标归各自权利人所有。

完整使用边界与免责条款见 `README.md` 末尾免责声明。
