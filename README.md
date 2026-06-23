# Redmi Note 5A (ugg) 关机插电自动开机修复

## 背景

Redmi Note 5A Prime (ugg/ulysse)，电源键完全失灵，无法通过按键开机。
需要实现关机后插充电器自动开机，绕过损坏的电源键。

## 环境

| 项目       | 值                                                    |
| ---------- | ----------------------------------------------------- |
| 设备       | Xiaomi Redmi Note 5A Prime (ugg/ulysse)               |
| ROM        | Nusantara Project, Android 12 (SQ3A.220705.004)       |
| Kernel     | 4.9.326-Archipelago+                                  |
| Bootloader | 已解锁                                                |
| Root       | Magisk v30.7                                          |
| Boot 分区  | `/dev/block/mmcblk0p21`（64 MB）                      |
| System 分区 | `/dev/block/mmcblk0p24`（system-as-root，挂载于 `/`） |

## 问题分析

Android 设备关机后插充电器，内核会以 **charger 模式**启动（`androidboot.mode=charger`）。
init 进程检测到该模式后，触发 `on charger`，执行 `class_start charger`——启动充电动画服务，而非完整启动系统。

要实现自动开机，只需在 `on charger` 触发时额外执行 `setprop sys.powerctl "reboot"`，让 init 立即重启进入正常模式。

## 解决方案：直接修改系统分区 init.rc

### 原理

修改 `/system/etc/init/hw/init.rc` 中的 `on charger` 段，在 `class_start charger` 后追加 `setprop sys.powerctl "reboot"`：

```diff
 on charger
     class_start charger
+    setprop sys.powerctl "reboot"
```

### 步骤

```bash
# 1. 连接 ADB（设备需已开机且有 root）
adb connect <IP:PORT>

# 2. 重新挂载根分区为可写
adb shell su -mm -c "mount -o rw,remount /"

# 3. 拉取 init.rc 到本地编辑
adb pull /system/etc/init/hw/init.rc

# 4. 编辑文件，找到以下位置并添加一行
#    on charger
#        class_start charger
#        setprop sys.powerctl "reboot"   ← 添加此行

# 5. 推送回设备
adb push init.rc.modified /data/local/tmp/init.rc.modified
adb shell su -mm -c "cp /data/local/tmp/init.rc.modified /system/etc/init/hw/init.rc"

# 6. 验证修改
adb shell su -mm -c "grep -A3 '^on charger$' /system/etc/init/hw/init.rc"
# 应输出:
#   on charger
#       class_start charger
#       setprop sys.powerctl "reboot"

# 7. 关机测试
adb shell su -mm -c "reboot -p"
# 插充电器 → 应自动开机
```

### 恢复方法

刷回原厂 system 分区镜像，或手动还原修改：

```bash
adb shell su -mm -c "mount -o rw,remount /"
adb shell su -mm -c "sed -i '/setprop sys.powerctl \"reboot\"/d' /system/etc/init/hw/init.rc"
```

## 为什么其他方案不工作

### 方案 A：Magisk 模块（overlay.d）

Magisk 模块通过 Magic Mount 在 `/data/adb/modules/` 下覆盖系统文件。
但在 **charger 模式下 `/data` 分区未解密/未挂载**，Magic Mount 不生效。

### 方案 B：RTC wakealarm

尝试使用 RTC 定时唤醒（`/sys/class/rtc/rtc0/wakealarm`），但该设备的 kernel DT 未设置 `qcom,qpnp-rtc-alarm-pwrup` 属性，硬件不支持从关机状态通过 RTC 唤醒。

### 方案 C：Magisk overlay.d（ramdisk）

Magisk 在 boot 镜像 ramdisk 中支持 `overlay.d/` 目录存放自定义 `.rc` 文件。
但在 charger 模式下，magiskinit 可能无法完整初始化，导致 overlay.d 中的 `.rc` 文件不被加载。

## 安全性与稳定性说明

### 为什么这个方案是安全的

1. **修改极小**：仅在现有 `on charger` 段中增加一行，不改变任何现有逻辑
2. **零常驻开销**：`on charger` 仅在 charger 模式下触发，正常开机时永不执行
3. **系统内建命令**：`setprop sys.powerctl` 是 init 进程直接处理的内建命令，无需外部依赖
4. **先充电后重启**：`class_start charger` 在原行先执行，充电服务会短暂运行，然后才重启

### 可能的风险

- **低电量循环**：电池极度亏电（<1%）时，插电自动开机 → 系统启动因电量不足关机 → 再次进入 charger 模式 → 循环。实际情况中硬件会在电量不足以启动时直接显示空电池图标，不会进入此循环
- **ROM 更新覆盖**：更新 ROM / 重新刷机后会丢失修改，需重新操作

### 持久性前提

本方案依赖 **dm-verity 已禁用**（自定义 ROM 通常如此）。若修改后重启即被还原，说明 dm-verity 仍处于启用状态，需先解锁或禁用 verity。

## 文件修改清单

| 文件                                            | 操作           |
| ----------------------------------------------- | -------------- |
| `/system/etc/init/hw/init.rc`                   | 修改（已持久化） |
| `/data/local/tmp/init.rc`                       | 临时文件，可清理 |
| `/data/local/tmp/init.rc.modified`              | 临时文件，可清理 |
| `/data/local/tmp/boot.img`                      | 原始 boot 备份  |
| `/data/local/tmp/new-boot.img`                  | 临时文件，可清理 |

## 参考

- Magisk 源码：<https://github.com/topjohnwu/Magisk>
- Android init 文档：<https://android.googlesource.com/platform/system/core/+/main/init/README.md>
- anasfanani/magisk-autoboot: <https://github.com/anasfanani/magisk-autoboot>
