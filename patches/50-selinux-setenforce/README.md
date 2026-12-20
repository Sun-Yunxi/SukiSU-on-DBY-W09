# 50-selinux-setenforce（按序应用）

本目录是 4.19.157 SUNYUNXI 内核 SELinux 可切换 + 春秋 `selinux_hide` 隐蔽加固的补丁集合，**按文件名顺序叠加应用**在 `sources/kernel`（原厂树）+ `00-base`/`10-kernel`/`20-susfs`/`30-ksu`/`40-version` 已应用后的构建树上（构建树位于 NAS `/vol2/dby_aptx_work/stock/kernel-dby-w09-4.19-susfs`，`drivers/kernelsu` 来自 SukiSU Nova v3.0.0 unity 下游）。

| 顺序 | 文件 | 作用 | 适用配置 |
| --- | --- | --- | --- |
| 1 | `selinux_enforcing_switch_v2.patch` | 恢复标准周期 `setenforce` 热切换：`hooks.c` 默认 `selinux_enforcing_boot = 1` 并恢复 `enforcing_setup("enforcing=")`；`selinuxfs.c` `sel_write_enforce()` 恢复按写入值调用 `enforcing_set()`（原厂被硬编码 `new_value = 0`） | permissive 可切换版需 `CONFIG_SECURITY_SELINUX_DEVELOP=y`；enforcing 锁定版保持 `=n` |
| 2 | `selinux_hide_status_v3.patch` | 让 `selinux_hide` 真正净化 `/sys/fs/selinux/status` 与 `/enforce`（app UID `>= 10000`）：`selinux_hide.c` 的 `ksu_prepare_fake_status_page()`/`ksu_refresh_fake_status()` 改为静态干净页（`version=1, enforcing=1, deny_unknown=1`；`<6.10` 时 `sequence=0, policyload=0`，`>=6.10` 时 `4/1`），`ksu_sel_open_handle_status()` 加 `current_uid().val < 10000` 早退；`selinuxfs.c` 的 `sel_read_enforce()` 对 `ksu_selinux_hide_running && uid>=10000` 返回 `"1"`，`sel_open_handle_status()` 对同条件把 `filp->private_data` 指向 `fake_status`（同时覆盖 read 与 mmap） | 需 `CONFIG_KSU_SUSFS=y`、`KSU_HAS_ARM64_SELINUX_HIDE` |
| 3 | `selinux_netlink_mmap_v4.patch` | 兜底与旁路封堵：`selinuxfs.c` 的 `sel_read_handle_status()`/`sel_mmap_handle_status()` 在 `BUG_ON(!status)` 后同样强制 `status = fake_status`（防 fd 在 hide 生效前/由 root 打开后传递）；`netlink.c` 的 `selnl_notify()` 改用 `netlink_broadcast_filtered()`，`selnl_broadcast_filter()` 对 `ksu_selinux_hide_running` 且接收 socket `__kuid_val(sock_i_uid(dsk)) >= 10000` 丢弃 `SETENFORCE`/`POLICYLOAD` 广播 | 同 v3 |

- SHA256：
  - `selinux_enforcing_switch_v2.patch` `4a8844b9da64dcc8937e3dc7c9686d905a5c91d6a619c506af1fb649ca0ef973`
  - `selinux_hide_status_v3.patch` `dfadb808e5c46be91235a847229fafac1489d7b41d65e232e010def827e6a173`
  - `selinux_netlink_mmap_v4.patch` `f970de67be13bfcd975807ff92152a3f81ce53a3165698f83c9f17cb4af1d2e9`
- v3 之前 `selinux_hide.c` 的 `ksu_prepare_fake_status_page()`/`ksu_refresh_fake_status()` 形态来自 `30-ksu/ksu-source/ksu-selinux-status.patch`，v3 在其基础上改写，应用时须先打 30-ksu。
- 其余相关源码结论（UID 过滤、hook 覆盖、`setenforce` 兼容性、`selinux_hook` 与 4.19 嵌入式说明）见 `sources/README.md` 第 4 节与工作区 `报告-离线可行性分析.md` 第十三、十四节。
