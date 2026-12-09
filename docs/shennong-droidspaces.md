# 小米 14 Pro (shennong) GKI 内核编译 —— 启用 Droidspaces 容器支持

> 本文记录在 **Xiaomi 14 Pro / SM8650 / Android 17 (HyperOS OS4)** 上，为 Droidspaces 容器运行时重新编译 GKI 内核的完整过程、失败原因与可复现参数。
> 目标是在**保留现有 Root（SukiSU-Nova，由第三方内核提供）、用户数据与现有功能**的前提下，只增加容器所需的内核能力。

---

## 1. 环境事实

| 项目 | 值 |
|---|---|
| 机型 / 代号 | Xiaomi 14 Pro / `shennong`（SM8650）|
| 系统 | Android 17 / `CP2A.260605.016` |
| 内核 | `6.1.157-android14-11-g14047afecd8b-ab16012876` |
| 内核类型 | GKI（`CONFIG_MODVERSIONS=y`、LTO thin、CFI、`ANDROID_KABI_RESERVE`）|
| 页大小 | 4096（4K）|
| 分区 | `boot_a` / `init_boot_a` / `vendor_boot_a` / `vbmeta_a`，slot `_a` |
| Bootloader | 已解锁（`fastboot getvar unlocked: yes`）|
| Root | KernelSU（SukiSU-Nova，`CONFIG_KSU=y` + `init_boot` 内 LKM）|
| SELinux | Enforcing |

> [!NOTE]
> **术语说明：本文中的「参考内核」指什么**
>
> 设备上实际运行的内核**不是小米出厂内核**，而是一位第三方开发者编译的 GKI 内核（SukiSU-Nova 构建号 35138，`CONFIG_KSU=y` + SUSFS + BBG），刷入后可正常开机，Root 也由它提供。
> 排查开始时，用户的内核已被这版替换，因此**本文所有配置对比、版本串对齐、源码提交锁定，都是以这版「能开机的参考内核」为基准**，而不是以小米出厂内核为基准。

---

## 2. 为什么不能直接用 AOSP GKI 源码编译

设备上运行的参考内核并非纯 AOSP GKI，带有以下**AOSP 源码树中不存在的私有特性**：

| 配置 | 作用 | AOSP 6.1 树 |
|---|---|---|
| `CONFIG_KSU` + `KSU_SUSFS_*` + `KPM` | KernelSU 内置 + SUSFS 隐藏 | ❌ 无 |
| `CONFIG_BBG` / `baseband_guard` LSM | 基带分区写保护 | ❌ 无 |
| `CONFIG_MEMFD_ASHMEM_SHIM` | ashmem → memfd 兼容层 | ⚠️ 曾被 revert，需自行打补丁 |
| `CONFIG_TCP_CONG_BBR3` / `DEFAULT_BBR3` | 小米拥塞控制 | ❌ 无 |

**实测结论**：用纯 AOSP 树编译的内核，即使版本号与配置完全对齐，也会出现：

```
init: Service 'wfdhdcphalservice' (pid xxx) received SIGSYS
init: Service 'vendor-qti-media-c2audio-hal-1-0' (pid xxx) received SIGSYS
→ system_server 崩溃循环，卡在开机动画（第二屏）
```

厂商 HAL 的 seccomp 策略与上述私有实现耦合，缺少时进程被 `SIGSYS` 杀死，系统无法完成启动。

**因此正确路线是：使用已经集成这些补丁的 GKI 构建项目重新编译，而不是从 AOSP 裸树开始。**

---

## 3. 两种"卡屏"现象与成因

### 3.1 卡第二屏（开机动画），系统起不来

- 内核能起、厂商模块能加载（`uname -r` 正常）
- `sys.boot_completed` 始终为空
- `dmesg` 出现 `SIGSYS`（`wfdhdcphalservice`、`c2audio-hal`）

**成因**：内核缺少厂商私有补丁（见第 2 节）。

### 3.2 卡第一屏（厂商 logo），内核几乎未启动

构建项目默认产物存在以下问题：

| 问题 | 表现 |
|---|---|
| 版本串与设备不一致，例如 `6.1.157-android14-11-g9cfe9559757b8-ab10021659-4k` | `vendor_boot` 一阶段模块 vermagic 校验失败 |
| `CONFIG_ZRAM` / `CONFIG_ZSMALLOC` 被编成内建 `y`（参考内核为模块 `m`）| 早期启动阶段异常 |
| 内核源码未锁定到参考内核对应提交 | 代码行为与参考内核不同 |

**实测**：仅修正版本串（第 2 版）仍然卡第一屏；同时**锁定源码提交 `14047afecd8b`** 且**将 ZRAM/ZSMALLOC 改回 `m`** 后（B 版）才正常开机。

> 注：这两项是同时修改的，未单独隔离验证。若后续再遇到，可做单变量对照实验。

---

## 4. 本仓库的 5 个定制提交

| # | 提交内容 | 目的 |
|---|---|---|
| 1 | 构建矩阵裁剪为单一版本 `6.1.157 / 2025-12` | 原矩阵有 26 个版本，全跑耗时 26 小时+ |
| 2 | `KMI_LOCAL` 固定为 `-android14-11-g14047afecd8b-ab16012876` | 版本串与设备逐字符一致 |
| 3 | 同步源码后 `git checkout 14047afecd8b` | 内核代码与设备内核同源 |
| 4 | 关闭 `use_zram`（脚本层面不再改 ZRAM 为内建）| 避免卡第一屏 |
| 5 | 追加 `USER_NS` / `MACVLAN` / `IP6_NF_NAT` / `IP6_NF_TARGET_MASQUERADE` | 补齐 Droidspaces 可选项 |

---

## 5. 复现步骤

### 5.1 触发构建

GitHub → 本仓库 → **Actions** → `内核构建 - Android 14 (6.1)` → **Run workflow**

| 参数 | 值 |
|---|---|
| kernelsu_variant | `SukiSU-Nova` |
| build_channel | `正式 (Release)` |
| use_kpm | ✅ |
| use_bbg | ✅ |
| **use_zram** | ❌ **必须关闭** |
| use_net_enhance | ❌ 关闭 |
| **droidspaces** | `678` |
| artifact_upload_mode | 仅上传 AnyKernel3.zip |
| 其余 | 默认 |

构建耗时约 **55–75 分钟**。

### 5.2 刷入前自检（三项，缺一不可）

```bash
# 1) 版本串必须逐字符一致
strings Image | grep "Linux version 6.1"
# 期望：6.1.157-android14-11-g14047afecd8b-ab16012876

# 2) ZRAM / ZSMALLOC 必须是模块
grep -E "^CONFIG_ZRAM=|^CONFIG_ZSMALLOC=" Image.config
# 期望：均为 =m

# 3) 容器必需项
grep -E "^CONFIG_(PID_NS|SYSVIPC|IPC_NS|DEVTMPFS)=" Image.config
# 期望：均为 =y
```

任一项不符，**不要刷入**。

### 5.3 刷入

使用 **SukiSU Nova → 安装 → 选择 AnyKernel3.zip**（AnyKernel3 会自动处理 vbmeta 标志）。

### 5.4 验证

```bash
uname -r                                   # 版本串
getprop sys.boot_completed                 # 应为 1
ls /proc/self/ns/                          # 应出现 pid
su -c '/data/local/Droidspaces/bin/droidspaces check'
```

期望结果：

```
[MUST HAVE]    10/10 ✓
[RECOMMENDED]  10/10 ✓
[OPTIONAL]     21/23 ✓ （仅 CPU 限制 / 进程数限制缺失，见第 6 节）
```

---

## 6. 已知限制（GKI 结构性限制，无法解决）

| 缺失项 | 影响 | 原因 |
|---|---|---|
| `CONFIG_CFS_BANDWIDTH` | `--cpus=N` 被跳过 | 改变调度器结构体 → 数千导出符号 CRC 变化 |
| `CONFIG_CGROUP_PIDS` | `--pids-limit=N` 被跳过 | 改变 cgroup 结构体，同上 |

开启这两项需要**用同一份源码重编全部 400+ 厂商模块**并同时刷入 `vendor_boot` / `vendor_dlkm` / `system_dlkm`。由于厂商模块为预编译且无源码，本机不可行。

**其余功能完全不受影响**（内存限制、swap 限制、CPU 绑定、macvlan、NAT66、sandbox 均正常）。

---

## 7. 回滚方法

刷机前务必备份分区（`dd` 或 root 下 `cp`）。注意：这里的 `boot_a_stock.img` 实际保存的是**那版可正常开机的第三方内核**，文件名沿用习惯叫法：

```bash
su -c 'cp /dev/block/by-name/boot_a      /sdcard/boot_a_stock.img'
su -c 'cp /dev/block/by-name/init_boot_a /sdcard/init_boot_a_stock.img'
su -c 'cp /dev/block/by-name/vbmeta_a    /sdcard/vbmeta_a_stock.img'
```

回滚：

```bash
fastboot flash boot_a      boot_a_stock.img
fastboot flash init_boot_a init_boot_a_stock.img
fastboot flash vbmeta_a    vbmeta_a_stock.img
```

**卡死时进入 fastboot**：同时按住「电源键 + 音量减」约 12 秒。

---

## 8. 崩溃现场取证（小米 ramoops）

若内核在启动早期崩溃，bootconfig 中已配置：

```
block2mtd.block2mtd=/dev/block/by-name/oops,2097152
mtdoops.dump_oops=1
```

系统恢复正常后，可读取该 2MB 分区拿到 panic 时的完整 dmesg：

```bash
su -c 'strings /dev/block/by-name/oops | tail -200'
```

这是定位"卡第一屏"最直接的证据来源。

---

## 9. 维护注意事项

1. **不要直接点 `Update branch` 后就编译**：上游同样修改了 `.github/workflows/build.yml`，合并可能冲突，会破坏本仓库的 5 个定制提交。若需跟随上游，先解决冲突再构建。
2. **SukiSU 管理器与内核版本必须匹配**：`build_channel` 选「正式 (Release)」会自动对齐；若管理器自行更新，需重新编译内核。
3. **每次重建都要执行 5.2 的三项自检**，尤其是 `ZRAM=m` 与版本串 —— 上游若改了默认值，会重新引入"卡第一屏"。
4. **不要开启 `CFS_BANDWIDTH` / `CGROUP_PIDS`**，见第 6 节。

---

## 10. 关键结论速查

```
内核源码提交 : 14047afecd8b（AOSP kernel/common，android14-6.1）
版本串       : 6.1.157-android14-11-g14047afecd8b-ab16012876
kABI 补丁    : Droidspaces 官方 678 变体
ZRAM         : 必须为 m（内建 y 会卡第一屏）
必需配置     : PID_NS, SYSVIPC, IPC_NS, DEVTMPFS
可选配置     : USER_NS, MACVLAN, IP6_NF_NAT, IP6_NF_TARGET_MASQUERADE
禁止配置     : CFS_BANDWIDTH, CGROUP_PIDS（破坏 GKI kABI）
```
