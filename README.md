# Linux 4.4.302 for TCL/Alcatel 3T 8 (MT6739 / a3a84g)

面向 TCL Alcatel 3T 8（9027W / 9027X）、iEnglish 4（E8）等 **MT6739 + a3a84g** 平板的 Linux 4.4.302 内核源码。

基于 TCL/Alcatel 官方 GPL 4.4.95 源码，与 Linux 4.4.302 LTS 做三方合并，并集成 SukiSU Ultra（ARM32 内核态 Root）。

## 设备与基线

| 项 | 值 |
|---|---|
| SoC | MediaTek MT6739（32-bit ARMv7，A-only，non-SAR） |
| 设备 | TCL Alcatel 3T 8（9027W）、iEnglish 4（E8，型号 9011） |
| 板级项目 | `a3a84g`（`ro.product.board` 同名） |
| 原厂内核 | Linux 4.4.95+（gcc 6.3.1 Linaro，2024-05-30 构建） |
| 系统 | Android 8.1.0（O11019），vendor 分区独立 |

### 源码来源

- **MediaTek/TCL 4.4.95 GPL 树**：`github.com/xmusjackson/android_kernel_tcl_A3A_8_4G_TMO`，基线提交 `ee84f396`（对应 TCL 官方 `a3a84gtmo_9027_GPL_SourceCode_20211118.tar.xz`）。
- **vanilla Linux 4.4.95**：`2345b9b0`（校验合并基）。
- **vanilla Linux 4.4.302**：`892108ce`（kernel.org 最终 4.4 LTS）。
- **本仓库**：`union` 分支，`057df736`，annotated tag `v4.4.302`。从 MTK 树到 HEAD 共 23 个提交。

合并方式：以 vanilla 4.4.95 为 base，4.4.302 为 stable，MTK 树为 master，做三方合并；126 个冲突文件先整文件/逐 hunk union 解决，再按编译错误逐文件回退或三方合并（MTK 的 uid 扩展、inet_diag、m4u、usb gadget 等保留 MTK 版本）。

## 相对原厂的主要改动

1. **升级到 Linux 4.4.302**：引入上游 4.4.3xx 的安全与稳定性修复（含 PTI/KAISER、futex、网络栈、ext4、f2fs、USB 等）。
2. **恢复 Android 多设备 binder**：`/dev/binder`、`/dev/hwbinder`、`/dev/vndbinder`（原厂 binder 驱动 + `binder,hwbinder,vndbinder`），并把 `security_binder_*` 调用适配到 `const struct cred *` 版本，否则 hwservicemanager 无法启动、卡第一屏后重启。
3. **内置 SukiSU Ultra（builtin-new，ARM32）**：`drivers/kernelsu`，`CONFIG_KSU=y`、`CONFIG_KSU_TAMPER_SYSCALL_TABLE=y`、`CONFIG_KSU_LSM_SECURITY_HOOKS=y`、`CONFIG_KALLSYMS_ALL=y`、`CONFIG_KSU_SHELL_HAS_SU_ALWAYS=y`。
4. **保留 MTK 私有扩展**：`kuid_t uid` 版 `flowi4_init_output`/`ip6_update_pmtu`/`ip6_redirect`、`inet_diag`、`m4u`（gup_flags）、USB gadget、hrtimer/net(x)attr 等；仅对 union 拼接损坏的通用文件取 4.4.302 版本。
5. **drivers/android、sound、zram、ext4、dm-bufio 等**按上游/MTK 取舍后的可编译状态（见 `CHANGELOG.md` 的 23 个提交）。

## 编译

依赖：ARM 交叉编译器（GCC 6.3.1 Linaro 或 GCC 6.4.0 nolibc `arm-linux-gnueabi-`）、GNU make、python2（MTK `tools/dct/DrvGen.py` 需要）。

```sh
export ARCH=arm
export CROSS_COMPILE=arm-linux-gnueabi-
make O=out a3a84g_defconfig
make -j$(nproc) O=out zImage
```

产物为 `out/arch/arm/boot/zImage`。本设备 boot 镜像格式为 `ANDROID!` v0、page 2048，kernel = zImage + 原厂 DTB（append），ramdisk 为原厂 ramdisk；DTB/ramdisk 不包含在本源码仓库中，需要从原厂 `boot.bin` 提取或使用你自己的打包脚本。

> 注意：MTK 的 `DrvGen` 需要 python2；若系统没有 `python`，Makefile 里的 `python=python` 需要指向一个 python2 可执行文件。

## 已知状态（iEnglish 4 实机）

- 内核可正常开机，`uname -r` = `4.4.302`；Android 8.1 vendor 正常运行。
- WiFi（`wlan_drv_gen2.ko`/`wmt_drv.ko`）、蓝牙、GPS、FM、传感器、摄像头、充电正常（原厂 vendor 模块配合 CRC 补丁加载，见下）。
- hwservicemanager / vndservicemanager 正常；SukiSU 管理器显示“工作中”。
- 设置里“内核版本”显示 4.4.95 是 ROM 资源字符串写死，可通过 RRO overlay 覆盖为 4.4.302（本源码不含该 overlay）。

### 关于 vendor 模块

原厂 `vendor/lib/modules/*.ko` 是按原厂内核编译的（vermagic `4.4.95+`、MODVERSIONS CRC）。要让它们在 4.4.302 上加载，需要：

1. 按本内核的 `Module.symvers` 重写 `.ko` 的 `__versions` CRC；
2. 把 vermagic 字符串 `4.4.95+` 原位改为 `4.4.302`；
3. 关闭 vendor 分区的 dm-verity（把 boot DTB 中 `/firmware/android/fstab/vendor` 的 `fsmgr_flags` 从 `wait,verify` 改为 `wait`）。

这些属于镜像打包步骤，不是源码内容。

## 许可

- 本仓库整体遵循 **GPL-2.0**，见根目录 `COPYING`。
- `drivers/kernelsu` 为 GPL-2.0，见 `drivers/kernelsu/LICENSE`（KernelSU / SukiSU Ultra 版权归其作者）。
- MediaTek / TCL 原始代码版权归其各自所有者；vanilla Linux 部分版权归 Linux 内核贡献者。

分发或二次修改时请保留上述版权与许可声明。

## 发布到 GitHub

```sh
tar xf linux-4.4.302-a3a84g-*.tar.xz
cd linux-4.4.302-a3a84g
git init && git add . && git commit -m "Linux 4.4.302 for a3a84g (MT6739)"
git remote add origin git@github.com:<user>/<repo>.git
git push -u origin main
```

建议使用**单次提交**（或 `git filter-repo` 清理）再推送：开发过程中曾把 `out/` 构建产物提交进本地历史，完整历史会包含数 GB 的二进制对象，不适合直接推到 GitHub。

## 免责声明

刷机、改分区有变砖与丢数据风险，需解锁 Bootloader；本项目仅提供源码，不附带任何原厂镜像、密钥或签名文件，按现状提供、不提供担保。

## 发布说明：Windows 托管兼容性

本仓库在 Windows 上整理并发布。为避开 Windows 保留设备名（AUX），
`drivers/gpu/drm/nouveau/nvkm/subdev/i2c/aux.c` 与 `aux.h` 已改名为
`aux_nvkm.c` 与 `aux_nvkm.h`，并同步更新了该目录的 `Kbuild` 与 `#include`。
代码内容不变；面向 MT6739 的构建不涉及 nouveau。
