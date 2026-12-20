# 华为 MatePad 2021（DBY-W09）HarmonyOS 4.0 内核 4.19.157 的 SukiSU Nova适配

**Sun-Yunxi Edition** · 4.19.157-perf+ · SukiSU Nova v3.0.0 · SUSFS v2.4.0

本仓库整理自华为官方 `DBY-W09_HarmonyOS4.0.0` 开源内核包，包含用于复现 `boot_dby_w09_419_*_sunyunxi.img` 系列的原始源码树、补丁、构建配置与版本元数据。
> **设备与适配范围**：华为 **MatePad 2021（DBY-W09）**。本套 boot 镜像**仅在 WQSQW 的 HarmonyOS 4.3 系统上完成适配**，**理论兼容原厂 HarmonyOS 4**；其他系统版本、其他机型或不同分区布局的设备未验证，请勿盲目刷入。
>
> **非官方声明**：本项目为个人第三方开发与源码整理，**与华为技术有限公司及其关联公司无任何隶属、合作、授权或认可关系**；HarmonyOS、MatePad、DBY-W09 等名称与商标归华为技术有限公司所有。本项目亦与 KernelSU、SukiSU Nova、SUSFS 等上游项目的官方开发者/社区**无隶属、合作或官方背书关系**，相关名称与商标归各自权利人所有。

## 配套管理器

本内核需搭配 **SukiSU Nova v3.0.0** 使用（原名 SukiSU Ultra）。

- 官方仓库：<https://github.com/SukiSU-Nova/SukiSU-Nova>
- 直接下载（arm64-v8a）：[下载 SukiSU Nova v3.0.0 (arm64-v8a)](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/download/v3.0.0/SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk "点击直接下载 APK")
- 全部版本 / 其他架构：前往 [Releases 页面](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/tag/v3.0.0) 查看

<details>
<summary><b> SHA256 校验值与验证方法（点击展开）</b></summary>

**文件名：** `SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk`

**SHA256：**
```text
1202adb835a64d8b3df703da7884a2966f8728c131cffb29fb5f48d31d81ac85

```
---

#### 如何校验？

> ️ **前置步骤**：请先打开 APK 文件所在的文件夹，然后在该文件夹地址栏输入 `cmd` 或 `powershell` 并回车，直接在当前目录打开终端。这样可以避免手动输入长路径导致报错。

**Windows (PowerShell)**：
```powershell
# 在 APK 所在目录打开 PowerShell，直接运行：
Get-FileHash -Path ".\SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk" -Algorithm SHA256 | Format-List

```
> 输出示例：
> ```
> Algorithm : SHA256
> Hash      : 1202ADB835A64D8B3DF703DA7884A2966F8728C131CFFB29FB5F48D31D81AC85
> Path      : D:\Downloads\SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk
> ```
> 对比 `Hash` 字段的值与上方 SHA256 是否一致（不区分大小写）。

**Windows (CMD)**：
```cmd
:: 在 APK 所在目录打开 CMD，直接运行：
certutil -hashfile "SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk" SHA256

```
> 输出示例：
> ```
> SHA256 哈希 SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk:
> 1202adb835a64d8b3df703da7884a2966f8728c131cffb29fb5f48d31d81ac85
> CertUtil: -hashfile 命令成功完成。
> ```
> 对比第二行的哈希值是否与上方一致。

**Linux / macOS**：
```bash
# 在终端中 cd 到 APK 所在目录，然后运行：
sha256sum SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk

```
> 输出示例：
> ```
> 1202adb835a64d8b3df703da7884a2966f8728c131cffb29fb5f48d31d81ac85  SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk
> ```
> 对比空格前的哈希值是否与上方一致。
>  **提示**：如果哈希值不匹配，说明文件在下载过程中损坏或被篡改，**请勿安装**，请重新下载。

</details>

---

本项目不重新分发安装包，以上均为官方直链，请自行核对版本与架构后下载。

---

## 1. 项目概览

| 项目 | 值 |
| --- | --- |
| 设备 / 型号 | 华为 MatePad 2021（DBY-W09） |
| 内核版本 | Linux 4.19.157-perf+ |
| 版本 banner | `Linux version 4.19.157-perf+ (Sun-Yunxi@SkyDiary) ... #6 SMP PREEMPT Sat Dec 19 12:30:00 CST 2026` |
| Root 方案 | SukiSU Nova **v3.0.0**（内核内置；KSU `version=35000` / `uapi=6` / `full=v3.0.0-1439545f@main`） |
| Root 隐藏 | SUSFS **v2.4.0**（内核 inline hook） |
| 编译工具链 | Android Clang 10.0.5（`r377782c`）+ GNU binutils 2.27（`aarch64-linux-android-4.9`） |
| 适配系统 | **WQSQW HarmonyOS 4.3（已适配）**；原厂 HarmonyOS 4（理论兼容，未实机验证） |
| 开源许可 | 分层许可：内核衍生部分 `GPL-2.0-only`，原创独立文档/脚本 `GPL-3.0-only`，上游组件保留各自许可，见第 5 节 |

## 2. 特点

- **官方基线二次开发**：基于华为 `DBY-W09_HarmonyOS4.0.0` 开源内核 4.19.157（kona 平台），保留原厂 boot v2 镜像格式、DTB、ramdisk 与 cmdline（`androidboot.selinux=enforce`），仅替换 gzip 内核。
- **SukiSU Nova v3.0.0 内核内置**：KernelSU 完整版本号 `35000` / UAPI `6` / `v3.0.0-1439545f@main`，SukiSU 管理器可正常显示完整内核版本；配套 APK 为 `SukiSU_Nova_v3.0.0-arm64.apk`。
- **SUSFS v2.4.0**：内核侧 inline hook 集成，支持挂载隐藏、路径隐藏等 SUSFS 特性。
- **SELinux 运行时热切换**（permissive 变体，`CONFIG_SECURITY_SELINUX_DEVELOP=y`）：
  - 开机默认 **Enforcing**；`su -c setenforce 0` / `setenforce 1` 可在运行期来回切换，`getenforce` 实时生效。
  - zygote 启动时处于 enforcing 状态，会为 app 安装 seccomp filter；切到 permissive 后已启动的 zygote 不刷新缓存，普通 app 仍保持 `Seccomp: 2`。
  - SukiSU 的 `ksu` 域按策略为 permissive 且 `allow ksu all`，su 具备 `SECURITY__SETENFORCE` 权限；普通 app 无该权限。
  - 另提供 **enforcing 变体**（`CONFIG_SECURITY_SELINUX_DEVELOP` 未设，与原厂编译期锁定方式一致）：`setenforce 0` 无法切换，始终 enforcing。
- **`selinux_hide` 状态净化**（app UID `>= 10000`）：
  - `/sys/fs/selinux/status`（含 **read 与 mmap**）：返回干净的出厂态状态页 —— `version=1`、`enforcing=1`、`deny_unknown=1`；4.19 旧内核基线 `sequence=0`、`policyload=0`；root/shell（UID `< 10000`）读取真实页。
  - `/sys/fs/selinux/enforce`（只读）：app UID 读取恒为 `1`；root 及写入路径走真实逻辑，`setenforce` 不受影响。
  - `/sys/fs/selinux/access`、`/context`、`/create`、`/relabel`、`/user`、`/member`、`/validatetrans`、`/proc/self/attr/current`、`security.selinux` xattr 等查询/写入路径：按 UID 与 seccomp 门控做过滤与隐藏。
  - **Netlink 广播过滤**：`SELNL_MSG_SETENFORCE` / `SELNL_MSG_POLICYLOAD` 通过 `netlink_broadcast_filtered()` 丢弃 app UID 接收者的消息，防止通过 netlink 旁路观察到 `setenforce 0`；root/系统进程不受影响。
- **状态页边界兜底**：`sel_read_handle_status()` / `sel_mmap_handle_status()` 对 app UID 强制使用 `fake_status`，即使 fd 在隐藏生效前打开或由其他进程传递也不会泄露真实状态页。
- **AVB 与打包**：使用原厂 boot v2 模板与测试 RSA2048 AVB key（非华为签名 key），`avbtool verify_image` 校验通过；刷入需解锁 bootloader。

## 3. 上游来源与许可

- 设备 / 项目：华为 MatePad 2021（DBY-W09），HarmonyOS 4。
- 官方开源页面：
  `https://consumer.huawei.com/en/opensource/detail/?siteCode=worldwide&keywords=DBY-W09_HarmonyOS4.0.0&fileType=openSourceSoftware&pageSize=10&curPage=1`
- 实际下载条目（见 `upstream/opensource-entry.json`，fileId 105877 / fileInfoId 102258）：
  - 名称：`DBY-W09_HarmonyOS4.0.0`
  - 大小：553.12 MB（压缩包 `DBY-W09_HarmonyOS4.0.0_opensource.tar.gz`，579,989,887 字节）
- 许可说明：
  - 内核主体为 Linux 4.19.157（华为 kona 平台定制），采用 **GPL-2.0-only WITH Linux-syscall-note**（见 `kernel/COPYING`）；按 GPLv2 要求，修改后的内核镜像对应的完整源码与补丁即本目录内容。
  - 开源包内其他组件（Huawei 模块、工具等）的许可与版权声明见 `upstream/NOTICE.html`（14,236,202 字节）以及 `upstream/README_*.txt`。
  - 集成的上游开源项目：SukiSU Nova（内核侧 GPL-2.0-only；管理器仓库 GPL-3.0）、KernelSU（GPL-2.0）、SUSFS / susfs4ksu（上游仓库 LICENSE 为 GPL-3.0）、Linux Kernel 社区（GPL-2.0-only）。各上游组件版权归各自作者所有。
  - 本仓库新增的适配补丁与文档：**GPL-2.0-only**（仅限本仓库原创部分，见第 5 节）；仅供同型号设备个人研究、调试与刷机使用。

## 4. 目录结构

```text
sources/
├─ README.md                        本文件（含末尾免责声明）
├─ LICENSE.md                       分层许可说明（内核衍生 GPL-2.0-only / 原创独立文档脚本 GPL-3.0-only / 上游各自许可）
├─ kernel/                          华为官方 Code_Opensource/kernel 原始源码树（4.19.157，约 88,670 文件 / 1.4 GB，未打补丁）
├─ upstream/                        官方包原始说明与声明
│  ├─ opensource-entry.json         官方开源页面 API 条目（下载 URL / 文件信息）
│  ├─ NOTICE.html                   Huawei 全量开源声明与各组件许可列表
│  ├─ README_Kernel.txt / README_Kernel_root.txt / README_MODULE.txt / README_Version.txt
├─ config/
│  ├─ config_dby_w09_419_permissive_susfs_sunyunxi   4.19 SUSFS permissive（可切换）最终 .config（DEVELOP=y）
│  └─ config_dby_w09_419_enforcing_susfs_sunyunxi    4.19 SUSFS enforcing（锁定）最终 .config（DEVELOP 未设）
├─ metadata_VERSIONS.txt            最终版本 banner、KSU 元数据、Image 与 boot SHA256
└─ patches/                         按应用顺序编号的补丁
   ├─ 00-base/
   │  ├─ kernel-tree/dby_w09_stock_419_permissive_sukisu.patch   原厂 4.19 基础适配（defconfig 启用 SELINUX_DEVELOP/KPROBES/KSU、drivers Kconfig+Makefile 等）
   │  └─ ksu-source/sukisu_nova_419_compat.patch                 SukiSU Nova 源码 4.19 兼容适配（nofault 接口、头文件、file_wrapper 降级等）
   ├─ 10-kernel/                    通用内核/华为源码修补（按序号应用）
   │  ├─ 0001-fs-namespace-add-path_umount.patch
   │  ├─ 0002-selinux-atomic-avtab-hashtab-alloc.patch
   │  ├─ 0004-arch-kprobes-without-huawei-debug.patch
   │  ├─ 0005-huawei-source-build-fixes.patch
   │  ├─ 0006-module-accept-4.2-crc.patch
   │  └─ 0007-selinux-state-drop-rticdata.patch                 selinux_state 移出 __rticdata 段，修复链接重定位溢出
   ├─ 20-susfs/
   │  ├─ susfs_patch_to_4.19.patch   SUSFS v2.4.0 4.19 移植补丁
   │  └─ susfs_huawei_fixups.patch   华为 4.19 源码上的 SUSFS 修正（namespace/super/task_mmu/kallsyms）
   ├─ 30-ksu/
   │  ├─ kernel-tree/   ksu-execve-hook.patch / ksu-reboot-hook.patch / ksu-setresuid-hook.patch
   │  └─ ksu-source/    ksu-boot-crown.patch / ksu-diag.patch / ksu-selinux-status.patch
   ├─ 40-version/
   │  └─ version_fix_35000_6.patch  KSU 版本元数据固定为 35000 / UAPI 6 / v3.0.0-1439545f@main
   └─ 50-selinux-setenforce/         SELinux 热切换与 selinux_hide 状态净化补丁组（应用顺序见其 README.md）
      ├─ README.md                   补丁顺序、改动函数与 SHA256
      ├─ selinux_enforcing_switch_v2.patch
      ├─ selinux_hide_status_v3.patch
      └─ selinux_netlink_mmap_v4.patch
```

> 说明：`kernel/` 是未打任何补丁的华为原树；应用补丁后的构建树不在本仓库内（构建方法见下节）。`patches/20-susfs/susfs_patch_to_4.19.patch` 中的 `fs/Makefile` 改动在原树上会 reject（与同型号参考实现一致），其余补丁已核对可应用；部分补丁行尾为 CRLF，`git apply` 时需 `--ignore-whitespace`。

## 5. 开源许可证（分层许可，方案 B）

本项目采用**分层许可**，按文件/组件来源分别适用许可，避免将不同上游协议混为单一许可：

| 范围 | 许可 | 说明 |
| --- | --- | --- |
| **内核衍生部分**：`kernel/`（华为 4.19.157 内核）及其衍生、修改内核树的补丁（`patches/00-base/`、`10-kernel/`、`20-susfs/`、`30-ksu/`、`40-version/`、`50-selinux-setenforce/` 中面向内核的补丁）与 `config/` | **GPL-2.0-only** | 与 Linux 内核 `GPL-2.0-only WITH Linux-syscall-note`、SukiSU Nova 内核侧（`kernel/LICENSE`、`selinux_hide.c` 的 `SPDX-License-Identifier: GPL-2.0-only`）一致；分发修改后的内核二进制时须按 GPLv2 提供完整可编译的对应源码 |
| **本仓库原创独立部分**：`README.md` 原创说明、`metadata_VERSIONS.txt`、`patches/50-selinux-setenforce/README.md`、`LICENSE.md` 及后续独立脚本/工具（不修改内核、可单独使用者） | **GPL-3.0-only**（单个独立脚本如需更宽松条款，可在文件头单独声明 MIT 或其他许可） | 便于与 SukiSU Nova 管理器/SUSFS 的 GPL-3.0 生态一致；若某个文件头另行标注许可，以该文件头为准 |
| **上游独立组件** | 各自原始许可 | 见下 |

上游组件原始许可与版权：

- Linux kernel / 华为 DBY-W09 内核源码：`GPL-2.0-only WITH Linux-syscall-note`（`kernel/COPYING`、`upstream/NOTICE.html`）。
- SukiSU Nova：内核侧 `GPL-2.0-only`（`kernel/LICENSE`）；管理器及仓库其他部分 `GPL-3.0`。
- KernelSU：`GPL-2.0`。
- SUSFS / susfs4ksu：上游仓库 `LICENSE` 为 `GPL-3.0`。

使用或再分发时请分别遵守对应部分的许可条款；完整上游声明见 `upstream/NOTICE.html`，分层许可说明见 `LICENSE.md`。

## 6. 构建方法与复现步骤

构建环境为 Debian（x86_64）；以下路径均为示例，请按实际环境替换：

1. 源码树：本仓库 `kernel/`（华为原树）按 `patches/` 顺序应用全部补丁后，再放入 SukiSU Nova v3.0.0 内核侧源码（`drivers/kernelsu` 与 `uapi`，需从 SukiSU Nova 上游仓库获取，不在本仓库内）。
2. 工具链：AOSP Clang 10.0.5（`clang-r377782c`）+ `aarch64-linux-android-4.9` GNU binutils 2.27；假设解压到 `$TOOLCHAIN` 目录。
3. 配置与编译：

   ```bash
   export PATH=$TOOLCHAIN/bin:$TOOLCHAIN/clang10/bin:$TOOLCHAIN/gcc49/bin:$PATH
   K=<应用补丁后的内核源码树路径>
   O=<输出目录>
   export KBUILD_BUILD_USER=Sun-Yunxi
   export KBUILD_BUILD_HOST=SkyDiary
   export KBUILD_BUILD_TIMESTAMP="2026-12-19 12:30:00 +0800"
   export TZ=Asia/Shanghai
   export KCFLAGS="-Wno-error -Wno-unknown-warning-option -Wno-unused-but-set-variable"

   make O=$O ARCH=arm64 CC=clang CROSS_COMPILE=aarch64-linux-android- CLANG_TRIPLE=aarch64-linux-gnu- \
        TARGET_BUILD_VARIANT=user merge_kona_defconfig
   # 按 config/config_dby_w09_419_permissive_susfs_sunyunxi（可切换）或
   # config/config_dby_w09_419_enforcing_susfs_sunyunxi（锁定）对齐选项：
   # CONFIG_KSU=y, CONFIG_KSU_SUSFS=y, CONFIG_KSU_SUSFS_INLINE_HOOK=y 及全部 SUSFS 子项,
   # CONFIG_KPROBES=y, CONFIG_KALLSYMS_ALL=y, CONFIG_MODVERSIONS=y,
   # CONFIG_SECURITY_SELINUX_DEVELOP=y（permissive 可切换版）/ 未设置（enforcing 锁定版）
   make O=$O ARCH=arm64 CC=clang CROSS_COMPILE=aarch64-linux-android- CLANG_TRIPLE=aarch64-linux-gnu- \
        TARGET_BUILD_VARIANT=user olddefconfig
   make O=$O ARCH=arm64 CC=clang CROSS_COMPILE=aarch64-linux-android- CLANG_TRIPLE=aarch64-linux-gnu- \
        TARGET_BUILD_VARIANT=user -j4 Image
   ```

4. 打包 boot 镜像（保留原厂 boot v2 模板 / ramdisk / DTB / cmdline，仅替换 gzip 内核并加测试 AVB footer）：

   ```bash
   打包脚本 `pack_stock_boot_args.py` 与 AVB 工具（`avbtool.py`、测试 RSA2048 key）为构建环境本地工具，不在本仓库内，请自行准备；用法示例：
   python3 pack_stock_boot_args.py \
     --image $O/arch/arm64/boot/Image \
     --out   <输出 boot.img> --work <临时目录>
   python3 avbtool.py verify_image \
     --image <输出 boot.img> --key <测试 AVB key>
   ```

- 版本串固定为 `4.19.157-perf+ (Sun-Yunxi@SkyDiary)`（`.scmversion` 为 `+`，build timestamp `2026-12-19 12:30:00 +0800`），SukiSU 完整版本 `35000` / UAPI `6` / `v3.0.0-1439545f@main`。
- 打包脚本使用测试 RSA2048 AVB key（非华为签名 key），刷入需解锁 bootloader；AVB `verify_image` 通过仅代表镜像结构/哈希一致。
- 最终产物哈希见 `metadata_VERSIONS.txt`：
  - permissive（可切换）：Image `7bb0a36e…`，boot `be48b5d8…`（build `#6`）。
  - enforcing（锁定）：Image `bcc94584…`，boot `5db5a420…`（build `#4`）。

## 7. 使用与验证提示

- 刷入仅替换 boot 分区（`fastboot flash boot boot_dby_w09_419_*_sunyunxi.img`），仍需先解锁 bootloader；刷入前请自行完整备份数据与原始 boot 镜像。
- 适配与验证环境：**仅 WQSQW 的 HarmonyOS 4.3 完成适配**；原厂 HarmonyOS 4 理论兼容但未实机验证，其他系统版本/机型请勿刷入。
- 预期行为（permissive 变体）：开机 `getenforce` 为 `Enforcing`；`su -c 'setenforce 0'` 后普通 app 仍显示 `Seccomp: 2`，`/sys/fs/selinux/status` 对 app UID 显示 `version=1, sequence=0, policyload=0, enforcing=1, deny_unknown=1`，`/sys/fs/selinux/enforce` 读取为 `1`；`su -c 'setenforce 1'` 可切回；root 读取以上节点为真实值。
- 安全审计兼容性提示：不同安全审计工具（如春秋 / DirtySepolicy）的判定用例可能随其版本更新而变化，内核仅完成编译、反汇编、打包与 AVB 校验，未上机实测，请按自身合法使用场景上机复测。

---

# 免责声明（DISCLAIMER）

**华为 DBY-W09 定制内核 (Sun-Yunxi Edition)**  
**最终用户许可、使用边界与免责声明 (Final User License, Usage Boundary and Disclaimer)**

- **版本号**：v1.0.0
- **发布日期**：2026年12月19日
- **适用对象**：所有下载、编译、刷入、分发或使用本内核及其相关源码、二进制文件的个人或组织（以下简称“用户”）。

> **非官方声明**：本软件为个人第三方修改，与华为技术有限公司及其关联公司无任何隶属、合作、授权或认可关系；HarmonyOS、MatePad、DBY-W09 等名称与商标归华为技术有限公司所有。本软件与 KernelSU、SukiSU Nova、SUSFS 等上游项目的官方开发者/社区亦无隶属、合作或官方背书关系，相关名称与商标归各自权利人所有。
>
> 本项目不对 HarmonyOS 或 Android 系统进行任何商业性再许可，亦不宣称获得任何官方认证或支持。

## 序言 (Preamble)

本内核（包含但不限于 `boot_dby_w09_419_permissive_susfs_sunyunxi.img` 及其衍生编译产物，以及配套的 sources 源码包，以下统称“本软件”）由独立开发者 Sun-Yunxi 基于 Linux Kernel、SukiSU-Nova、KernelSU、SUSFS、华为原设备公开源码等项目深度定制与二次开发而成。

本软件的核心技术特性（包括但不限于 SELinux 运行时热切换、底层状态页伪造、Netlink 广播过滤等）旨在提升极客用户对自有设备的绝对控制权，修复特定开源框架在特定内核版本下的状态泄露缺陷，并研究HarmonyOS4.3底层安全机制在特定内核版本下的状态暴露与一致性问题。

本软件绝非为任何破坏计算机信息系统安全、侵害第三方合法权益、破坏网络公平性或从事任何违法犯罪活动而设计。

本软件为个人开发者基于爱好的免费开源项目，非商业产品。原作者不提供任何形式的商业技术支持、SLA（服务等级协议）承诺或实时客服。

在您下载、编译、刷入或以其他任何方式使用本软件之前，请务必仔细阅读、充分理解并完全接受本声明的全部条款。您的任何使用行为，均将被视为您对本声明的无条件接受与签署。如果您不同意本声明的任何条款，请立即停止使用并彻底删除本软件的所有副本。

## 第一条：知识产权与开源协议声明 (Intellectual Property & Open Source License)

1. **开源协议约束（分层许可）**  
   本软件采用分层许可：内核衍生部分及修改内核的补丁遵循 GNU General Public License v2.0（GPLv2 / GPL-2.0-only）发布；本仓库原创的独立文档、元数据与独立脚本遵循 GPL-3.0-only（单个文件头另有声明的从其声明）；各上游组件保留原始许可（Linux 内核 GPL-2.0-only、SukiSU Nova 内核侧 GPL-2.0-only / 管理器 GPL-3.0、KernelSU GPL-2.0、SUSFS GPL-3.0）。完整的文件级许可说明见仓库 `LICENSE.md`。这意味着：
   - 您拥有自由运行、研究、修改和分发本软件（及各许可部分）的权利。
   - 传染性条款：如果您基于本软件的内核衍生部分进行修改、二次开发或衍生出新的内核项目，并对外公开发布或分发，您必须将您的衍生项目同样以 GPLv2 协议开源，并向所有获得您分发副本的人提供完整的、可编译的对应源代码；对 GPL-3.0 部分同样须遵守 GPLv3 的开源义务。
   - 禁止闭源商业化：严禁任何人对本软件或其衍生代码进行违反相应开源协议的闭源商业牟利行为（包括但不限于付费刷机服务、捆绑销售、作为商业产品的核心卖点等）。
2. **署名权与完整性保护**  
   在遵循 GPLv2 协议的前提下，任何对本软件的二次分发、修改或衍生，必须完整保留原作者（Sun-Yunxi）的版权声明、本声明文件（DISCLAIMER.md/README.md）以及核心代码中的作者标识。  
   严禁恶意抹除、篡改原作者信息，或将本软件的核心技术成果（如 SELinux 隐藏逻辑）包装为个人原创成果进行虚假宣传。对于违反上述条款的侵权行为，原作者保留通过 GitHub 提交 DMCA 删除通知、向相关平台投诉及采取一切必要法律手段维权的全部权利。
3. **上游项目致谢与合规**  
   本软件包含了大量来自开源社区的卓越贡献。原作者在此向 Linux Kernel 社区、tiann (KernelSU)、SukiSU 社区、sidereal1s (SUSFS) 等上游项目开发者致以最诚挚的敬意。本软件的发布严格遵循上游项目的开源协议，未侵犯任何第三方的知识产权。

## 第二条：严禁非法与违规用途 (Prohibition of Illegal and Unauthorized Usage)

本软件提供的 Root 权限、SELinux 状态修改及底层隐藏功能，具有极高的系统权限。用户必须保证，对本软件的使用仅限于合法的个人设备调试、技术研究、隐私保护及非破坏性的系统功能扩展。

严禁（包括但不限于）将本软件用于以下任何场景：

1. **金融合规使用**  
   严禁利用本软件从事或协助任何破坏金融管理秩序、违反金融监管规定的活动，包括但不限于洗钱、信用卡欺诈、恶意套现、刷单、虚假交易、恶意套取平台补贴、虚构交易套取优惠等损害平台合法权益的行为等任何危害金融安全或损害金融机构、第三方支付平台及用户合法权益的行为。
2. **网络作弊与外挂制作**  
   严禁利用本软件制作、发布、使用任何形式的游戏外挂、自动化脚本（挂机脚本）、内存修改器或其他破坏游戏平衡的工具，或从事其他扰乱在线游戏、竞技软件、社交平台正常秩序的行为。
3. **位置伪造与考勤作弊**  
   严禁配合其他虚拟定位模块，从事虚假考勤、虚假打卡、伪造地理位置等欺诈行为或逃避监管的行为。
4. **破坏计算机信息系统安全**  
   严禁利用本软件获取的底层权限，对他人设备、公共网络服务、企业内网进行非法入侵、权限提升、植入恶意代码、勒索加密或分布式拒绝服务（DDoS）攻击。
5. **其他违反法律法规的行为**  
   严禁将本软件用于任何违反《中华人民共和国网络安全法》、《中华人民共和国数据安全法》、《中华人民共和国刑法》及其他适用国家或地区法律法规的行为。

**违约后果**：本软件为纯开源项目，原作者不收集、不存储任何用户信息、设备标识或使用记录，亦不具备识别特定用户的能力。若用户违反上述规定，将本软件用于非法或违规用途，由此产生的一切民事纠纷、行政处罚乃至刑事责任，均由违规用户个人独立、全额承担，与原作者（Sun-Yunxi）及上游开源项目开发者毫无关联。

## 第三条：风险自担与无担保声明 (Assumption of Risk & No Warranty)

在适用法律允许的最大范围内，原作者不对因使用或无法使用本软件而产生的任何直接、间接、附带、特殊、惩戒性或后果性损害（包括但不限于利润损失、商誉损失、业务中断、信息泄露）承担责任。

1. **底层操作的固有风险**  
   用户充分理解并认可：刷入第三方内核、修改设备 Bootloader、获取 Root 权限属于极高风险的底层硬件与固件操作。本软件为个人开发者基于兴趣发布的免费开源项目，非商业产品。本软件按“现状（AS IS）”提供，原作者不提供任何形式的明示或暗示的担保，包括但不限于对适销性、特定用途的适用性、非侵权性或无错误性的担保。
2. **设备损坏与变砖风险**  
   因刷入本软件导致的设备无法启动（Bootloop）、系统无法正常引导、基带/蓝牙/WiFi 等无线模块功能异常、硬件损坏（包括但不限于主板烧毁、字库损坏）、电池管理异常等任何软件层面或固件层面的故障，风险由用户自行承担。原作者不承担任何维修、更换或赔偿责任。
3. **数据丢失风险**  
   尽管刷写 Boot 分区通常不直接触碰 Data 分区，但底层操作存在不可控的异常中断风险。用户必须在操作前自行、完整地备份所有重要数据（包括但不限于照片、通讯录、微信/QQ聊天记录、工作文档、加密密钥等）。因使用本软件导致的任何数据丢失、损坏或无法恢复，原作者不承担任何数据恢复责任及连带的经济赔偿。
4. **账号封禁与业务中断风险**  
   原作者不保证本软件在任何时间点均能满足特定第三方应用的运行环境校验或兼容性要求。因使用本软件导致的第三方账号（如微信、QQ、银行账号、游戏账号）被限制功能、冻结或永久封禁，原作者不承担任何责任。
5. **官方保修丧失**  
   解锁 Bootloader 及刷入第三方内核将导致设备丧失华为官方保修资格。用户需自行承担后续设备硬件故障的维修费用。
6. **救济手段的限制**  
   用户确认，其在使用本软件前已具备相应的技术能力，并充分了解自行采取必要预防措施（包括但不限于数据备份、固件留存）的必要性与可行性。  
   原作者无义务向用户提供任何形式的技术救济，包括但不限于设备修复、系统恢复、固件回滚、数据还原或操作指导。用户因使用本软件而产生的任何救济需求，应自行解决或委托第三方处理，相关费用由用户自行承担，原作者对此不负任何协助义务或补偿责任。

## 第四条：技术支持与问题反馈 (Technical Support & Issue Tracking)

1. **无强制支持义务**  
   本软件为个人开发者基于爱好的免费开源项目，非商业产品。原作者不提供任何形式的商业技术支持、SLA（服务等级协议）承诺或实时客服。
2. **问题反馈规范**  
   若用户在使用本软件过程中遇到问题，欢迎通过 GitHub Issues 或酷安评论区进行反馈。为提高沟通效率，反馈时请务必提供：
   - 设备当前系统版本（HarmonyOS/EMUI 版本号）。
   - 内核版本及构建哈希（SHA256）。
   - 完整的内核崩溃日志（Panic Log）或复现步骤。

   原作者有权根据自身的空闲时间、技术能力以及问题的重要性，自主决定是否处理该反馈，且不承诺任何修复期限。对于因用户机型不匹配、操作不当或环境异常导致的问题，原作者有权拒绝处理。

## 第五条：声明的效力、修订与法律适用

1. **声明的制定与解释**

   本声明由原作者 Sun-Yunxi 制定并维护。对本声明条款的理解发生争议时，应结合本软件的开源性质、无偿性质及行业惯例进行解释；原作者有权对本声明的内容作出解释与修订。

2. **声明的修订与生效**

   原作者有权在不另行通知的情况下对本声明进行修订。修订后的声明自发布于原作者 GitHub 仓库主分支或酷安发布页之时起生效。

   本声明以原作者 GitHub 仓库主分支中公布的最新版本为准。已分发副本中所附带的声明文本可能滞后于最新版本，用户应以在线最新版本为准。用户在声明修订后继续使用本软件的，视为接受修订后的全部条款。

3. **可分割性**

   若本声明的任何条款被有权机关认定为无效或不可执行，该条款应在最小必要范围内被限缩或删除，本声明其余条款的效力不受任何影响，并应继续完全有效。

4. **法律适用与争议解决**

   本声明的订立、效力、解释、履行及争议解决，均适用中华人民共和国法律（不含冲突法规则）。

   因本声明或使用本软件引起的或与之相关的任何争议，双方应首先友好协商解决；协商不成的，任何一方均可向有管辖权的人民法院提起诉讼。

5. **完整协议**

   本声明与所适用的开源许可协议共同构成用户与原作者之间就本软件达成的完整约定，并取代双方之间此前就同一事项达成的任何口头或书面理解。

> By using this software, you acknowledge that you have read this disclaimer, understood it, and agreed to abide by its terms and conditions.

- **开发者**：Sun-Yunxi
- **开源协议**：GPL-2.0-only（内核衍生部分）+ GPL-3.0-only（本仓库原创独立文档/脚本），分层许可见 `LICENSE.md`
- **日期**：2026.12.19
