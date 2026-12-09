# 硬件与启动镜像笔记（iEnglish 4 / TCL Alcatel 3T 8，MT6739 a3a84g）

以下信息来自对原厂 `image_backup/*.bin`、`expdb` 启动日志与实机 adb 的核对，供其他移植者参考。

## 1. 平台与分区

| 项 | 值 |
|---|---|
| SoC | MT6739（ARMv7 32-bit，4×A53） |
| 板级 | `a3a84g`，`ro.board.platform=mt6739` |
| 内存 | 2 GB |
| 存储 | 16 GB eMMC，GPT |
| 分区布局 | A-only；无 `vbmeta` 分区 |
| boot | LBA 701696 起，24 MB（`ANDROID!` v0，page 2048） |
| vendor | 512 MB（ext4，独立分区） |
| system | 3 GB（ext4） |
| 加密 | userdata 使用 `forceencrypt`（metadata 分区） |

原厂 fstab（vendor 内）将 `system`/`vendor` 都标了 `verify`；但首阶段实际使用的是 **boot DTB 内** `/firmware/android/fstab` 节点的 `fsmgr_flags`。

## 2. Boot 镜像格式

| 字段 | 值 |
|---|---|
| 魔数 | `ANDROID!`，header v0 |
| page size | 2048 |
| kernel_size | 7,558,987（原厂） |
| kernel_addr | `0x40008000` |
| ramdisk_size | 1,038,050（原厂） |
| ramdisk_addr | `0x45000000` |
| tags_addr | `0x44000000` |
| cmdline | `bootopt=64S3,32S1,32S1 buildvariant=user` |

原厂 `kernel` 区 = zImage + **append 的 DTB**；DTB 起于 kernel 内偏移 `0x725578`，总长 68,051 字节（magic `0xd00dfeed`）。ramdisk 是 gzip cpio（35 项，含 `init`、`init.rc`、`fstab.enableswap`、`sbin/charger` 等），不含 `fstab.mt6739`。

DTB 中的 `/firmware/android/fstab`：

- `system`：`fsmgr_flags = wait,verify`
- `vendor`：`fsmgr_flags = wait,verify`（刷修改版 vendor 时需改为 `wait`，否则 dm-verity 判定损坏并重启）

## 3. 外设（来自 expdb 启动日志）

### 显示

- LCM 名：`otm1287a_tdt_dsi`（`[LCM] name: otm1287a_tdt_dsi`）
- 分辨率 800 × 1280；DSI `SYNC_PULSE_VDO_MODE`；4 lanes
- 时序：vact 4 / vbp 8 / vfp 8 / vact_line 1280；hact 4 / hbp 40 / hfp 24；PLL 222
- MTK 4.4.95 树中对应驱动目录：`drivers/misc/mediatek/lcm/otm1287a_tdt_video`

### 触摸

- Goodix GT9 系列（`Chip Type: GOODIX_GT9F`，`gtp_init_panel success`）
- X_MAX=800，Y_MAX=1275
- 原厂 log：`mtk-tpd Cap touch panel driver`

### 充电 / 电量

- 主 charger：`hl7057`（probe 成功；`i_set=850mA`，`cv=4400mV`）
- `bq25601`：硬件探测 `exist=0`，驱动被移除
- `wusb3801x`：probe 成功

### 传感器

- `stk3x1x`：PID 0x53（stk3331）→ 光感/距离
- `stk8baxx`：PID 0x87 → 加速度
- `n2dm`：probe 失败（未使用）

### vendor 模块

原厂 `/vendor/lib/modules`：

- `wmt_drv.ko`、`wlan_drv_gen2.ko`、`wmt_chrdev_wifi.ko`
- `bt_drv.ko`、`gps_drv.ko`、`fmradio_drv.ko`
- `met.ko`

这些模块没有对应源码（connectivity 只有 adapter），需要使用原厂 `.ko` + CRC/vermagic 补丁。

## 4. 原厂内核配置要点

- `CONFIG_ARCH_MTK_PROJECT=a3a84g`
- `CONFIG_MTK_PLATFORM=mt6739`
- `CONFIG_MTK_COMBO_CHIP=CONSYS_6739`
- `CONFIG_MTK_GPU_VERSION=rgx auckland 1.8ED`
- `CONFIG_MTK_MD1_SUPPORT=9`（ulwg；TMO 树默认 14 = ulfwg）
- `CONFIG_CUSTOM_KERNEL_LCM` 原厂包含：`otm1287a_pb_video`、`otm1287a_tdt_video`、`ili9881c_xy_video`、`ili9881c_tdt_3th_video`、`jd9365d_txd_4th_video`、`ili9881c_auo_5th_video`
  - 本机实际为 `otm1287a_tdt_dsi`
- `CONFIG_CUSTOM_KERNEL_IMGSENSOR`：`gc5025a/gc5035/hi556/ov5670` 等
- `CONFIG_CHARGER_BQ25601`、`CONFIG_CHARGER_HL7057`、`CONFIG_MTK_GSL3670`、`CONFIG_MTK_STK3X1X_TCT`、`CONFIG_MTK_STK8BAXX`、`CONFIG_MTK_WAPI_SUPPORT`

## 5. 其它

- 解锁 Bootloader 后，部分机型会出现 SIM/蜂窝数据异常（社区已知问题，与本内核无关）。
- 设备为 32-bit ARM：GSI 只能使用 `arm`（`a64` 需要 64-bit binder，本机无 `lib64`）。
- 设置里显示的“内核版本 4.4.95”来自 system 分区 `MtkSettings-overlay.apk` 的 `resources.arsc`（字符串 `def_kernel_about_phone`），不是真实内核版本。
