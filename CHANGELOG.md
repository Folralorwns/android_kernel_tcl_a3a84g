# Changelog

## v4.4.302 — 2026-12-10（首次开源）

合并基线：

| 项 | 提交 |
|---|---|
| vanilla Linux 4.4.95（base） | `2345b9b0` |
| vanilla Linux 4.4.302（stable） | `892108ce` |
| MediaTek/TCL a3a84g 4.4.95（master） | `36ff0d05`（上游镜像 `ee84f396`） |
| 合并后 HEAD / tag | `057df736` / `v4.4.302` |

从 MTK 树到 HEAD 共 23 个提交：

- `892108ce` vanilla 4.4.302
- `56cc225e` Merge vanilla 4.4.302 into MTK a3a84g tree (union resolution)
- `e398f24f` Fix union breakage: take upstream for core files, drop duplicate helper
- `549e38e6` union fix2: binder upstream, shash decl, gup durable args, drop migrate_irqs
- `af8ee111` union fix3: binder trio upstream, sound timer upstream
- `8a911e37` union fix4: vanilla binder+sound set, ext4 stray line, zram atomic read
- `f7a557ad` union fix5: cpufreq header master, ext4/route/raw/sysctl/task_mmu union repairs
- `cf8b3b24` union fix6: cpufreq.h from pure MTK tree 36ff0d05
- `d1c733ad` union fix7: core files three-way merge; cpufreq attr sigs, gud kref_read, mmc comm size
- `c6e18186` union fix8: take vanilla 4.4.302 for hrtimer/route/raw/task_mmu/rtc (heavy union damage)
- `4ac115d2` union fix9: stable hrtimer.c+hrtimer.h (drop MTK u64 slack), stable ext4 xattr and dm-bufio
- `4cba3b3c` union fix10: clean MTK hrtimer/net(x)attr (uid API), ion handle fn, gud gup args
- `eb797268` union fix11: MTK ip6_route.h + MTK usb configfs (union brace damage)
- `221df596` union fix12: MTK usb gadget stack (u_f.h duplicate decls)
- `96af0022` union fix13: MTK inet_diag, m4u gup flags
- `f5299665` chore: commit build artifacts for clean localversion
- `60bb588c` chore: untrack out/ build dir (keep localversion clean)
- `64df23e3` union fix14: restore MTK multi-device binder (hwbinder/vndbinder)
- `c31afb60` union fix15: adapt MTK binder to cred-based selinux hooks
- `e4784fb1` ksu: integrate SukiSU Ultra builtin-new arm32 driver (initial)
- `59674406` ksu: drop macro-expanded noinline inside attribute lists (GCC 6.4)
- `69c09c8c` ksu: enable KALLSYMS_ALL for symbol lookup robustness
- `057df736` defconfig: give shell su (KSU_SHELL_HAS_SU_ALWAYS)

### 关键修复点

1. **多设备 binder**：`/dev/binder` `/dev/hwbinder` `/dev/vndbinder` 三设备注册，修复 hwservicemanager 反复崩溃导致 `init: panic: rebooting to bootloader` 的问题。
2. **security hooks**：MTK binder 的 `security_binder_*` 调用适配 `const struct cred *` 参数版本。
3. **get_user_pages**：4.4.302 的 `__get_user_pages_locked(tsk, mm, start, nr_pages, pages, vmas, locked, notify_drop, flags)` 签名，MTK 的 `m4u`/`gud`/`tz_mod`/`pseudo_m4u` 调用点全部改到 `gup_flags` 形式。
4. **hrtimer**：放弃 MTK 对 `unsigned long` → `u64` 的 slack 修改，统一用上游 `hrtimer.c`/`hrtimer.h`。
5. **网络 uid 扩展**：保留 MTK 的 `kuid_t uid` 版 `flowi4_init_output`/`ip6_update_pmtu`/`ip6_redirect`，避免整文件替换导致网络栈 ABI 破坏。
6. **KSU**：SukiSU Ultra builtin-new（ARM32）集成，GCC 6.4 下处理 `noinline` 宏展开；`KALLSYMS_ALL` 保证 kallsyms 数据符号可解析；`KSU_SHELL_HAS_SU_ALWAYS` 允许 adb shell 使用 su。

### 已知问题

- vendor 分区开启 dm-verity 时，任何 vendor 修改都会被判损坏并触发重启；需要同时修改 boot DTB 中 `/firmware/android/fstab/vendor` 的 `fsmgr_flags`（`wait,verify` → `wait`）。
- 原厂 `vendor/lib/modules/*.ko` 需按本内核 `Module.symvers` 重写 CRC 并修改 vermagic 才能加载。
- 部分 MTK 私有外设驱动（如个别 charger/sensor 变体）未启用；在 iEnglish 4 实测机型上 WiFi/BT/传感器/摄像头/充电正常。
- 开发历史中曾提交 `out/` 构建产物；公开推送前建议使用干净的单次提交（见 README）。
