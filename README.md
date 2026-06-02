# Waydroid on Arch Linux — 安卓模拟器安装配置指南

在 Arch Linux 上通过 **Waydroid** 运行安卓应用和游戏的完整实战记录。

Waydroid 不是虚拟机，它基于 **LXC 容器** 运行完整的 Android 系统，共享宿主机内核，性能损耗极小。配合 Mesa/Vulkan 驱动，能直接调用 GPU 加速。

## 目录

- [前置条件](#前置条件)
- [安装步骤](#安装步骤)
- [引导记录：Rust binder 的坑](#引导记录rust-binder-的坑)
- [日常使用](#日常使用)
- [性能参考](#性能参考)
- [常见问题](#常见问题)
- [参考](#参考)

---

## 前置条件

| 要求 | 说明 |
|------|------|
| **Wayland** | Waydroid 在 Wayland 下运行最佳，原生支持。X11 用户需要额外配置 |
| **内核** | 推荐 linux-lts 或 linux 主线内核，需内建 `CONFIG_ANDROID_BINDER_IPC_RUST=y` |
| **GPU** | Mesa + Vulkan 驱动（Intel / AMD / NVIDIA 均可） |

### 确认你的环境

```bash
# 显卡
lspci | grep -i 'vga\|3d\|display'

# Mesa
pacman -Qs mesa

# Wayland
echo $XDG_SESSION_TYPE
```

---

## 安装步骤

### 1. 安装 Waydroid

```bash
sudo pacman -S waydroid
```

当前版本: `1.6.2-1` (2026-02)

### 2. 确认 Rust binder 驱动

现代 Arch Linux 内核（linux 和 linux-lts 均包含）已内建 **Rust 编写**的 binder 驱动：

```bash
zgrep CONFIG_ANDROID_BINDER /proc/config.gz
```

期望输出：

```
# CONFIG_ANDROID_BINDER_IPC is not set
CONFIG_ANDROID_BINDER_IPC_RUST=y
CONFIG_ANDROID_BINDER_DEVICES=""
```

确认已注册：

```bash
cat /proc/devices | grep binder
# 242 rust_binder
```

> 如果看到 `242 rust_binder`，说明 Rust binder 已就绪。如果没看到，可能是传统内核变体（如 linux-zen），需要安装 `binder_linux-dkms` 替代方案。参见[常见问题](#常见问题)。

### 3. 创建 binder 设备节点

Rust binder 注册了主设备号 **242**，但不会自动创建 `/dev/binder` 设备节点（这是 `CONFIG_ANDROID_BINDER_DEVICES=""` 的编译器默认值，且运行时 sysfs 参数 `rust_binder.rust_devices` 只读不可改）。

**创建节点：**

```bash
sudo mknod /dev/binder    c 242 0
sudo mknod /dev/hwbinder  c 242 1
sudo mknod /dev/vndbinder c 242 2
sudo chmod 666 /dev/binder /dev/hwbinder /dev/vndbinder
```

**配置开机自动创建**（systemd-tmpfiles）：

```bash
cat <<'EOF' | sudo tee /etc/tmpfiles.d/rust-binder.conf
c /dev/binder    0666 root root 242 0
c /dev/hwbinder  0666 root root 242 1
c /dev/vndbinder 0666 root root 242 2
EOF
```

验证：

```bash
sudo systemd-tmpfiles --create /etc/tmpfiles.d/rust-binder.conf
ls -la /dev/binder
```

### 4. 初始化 Waydroid 镜像

```bash
# 纯 AOSP（轻量，需自行侧载 APK）
sudo waydroid init

# 或带 Google Play 服务（推荐，大部分游戏需要）
sudo waydroid init -s GAPPS
```

会下载约 1~2 GB 的 Android 镜像，取决于网络速度。

### 5. 启动容器服务

```bash
sudo systemctl enable --now waydroid-container
```

### 6. 启动 Waydroid 会话

```bash
waydroid session start
```

或在后台启动：

```bash
waydroid show-full-ui &
```

---

## 引导记录：Rust binder 的坑

### 背景

传统的 Waydroid 安装指南都要求从 AUR 安装 `binder_linux-dkms`，这是一个 DKMS 内核模块，提供传统的 Android binder IPC 驱动。

但在 2026 年的现代 Arch Linux 内核（包括 6.18.x LTS）上，情况不同了：

### 踩坑过程

```
# 第一步：装 DKMS 模块 → modprobe 失败
modprobe: ERROR: could not insert 'binder_linux': Device or resource busy

# 为什么？因为内核自己带了！
zgrep CONFIG_ANDROID_BINDER /proc/config.gz
# CONFIG_ANDROID_BINDER_IPC_RUST=y  ← 内建，不是模块
```

内核的 **Rust binder**（`CONFIG_ANDROID_BINDER_IPC_RUST=y`）已经占用了 binder 基础设施，导致外部 DKMS 模块无法加载。但坑的是，`CONFIG_ANDROID_BINDER_DEVICES=""` 是编译期固定值，不会自动创建设备节点。

### 最终方案

| 尝试 | 结果 |
|------|------|
| 安装 `binder_linux-dkms` AUR | ❌ 被 Rust binder 抢占，无法加载 |
| 改内核参数 `rust_binder.rust_devices=binder,hwbinder,vndbinder` | ❌ sysfs 参数只读，运行时不可写 |
| 加 GRUB 内核启动参数同上 | ❌ 参数被接受，但设备节点仍不创建（内核 bug 或行为不一致） |
| **mknod + tmpfiles** | ✅ 最终可行的稳定方案 |

**总结：** Rust binder 驱动正常工作，只是没创建设备节点。手动 `mknod` 并用 systemd-tmpfiles 持久化即可。**不需要** DKMS 模块。

> 如果使用 linux-zen、linux-hardened 或其他没有 Rust binder 的内核变体，可以回退到 `binder_linux-dkms` 方案。

---

## 日常使用

### 安装 APK

```bash
# 从侧载
waydroid app install path/to/game.apk

# 如果有 GApps 镜像，直接从 Play 商店安装
```

### 快捷键

| 按键 | 功能 |
|------|------|
| `Alt+F1` | 切换全屏/窗口 |
| `Alt+F7` | 窗口菜单 |
| `Alt+Tab` | Waydroid 内应用切换 |

### 文件共享

Waydroid 会自动挂载 `~/Share` 目录到 Android 的 `/sdcard/Share`：

```bash
mkdir -p ~/Share
# 把 APK/文件丢进去
cp game.apk ~/Share/
# 在 Waydroid 内即可访问
```

### 网络

Waydroid 使用共享网络模式，正常情况下直接可用。

如果开了 VPN / 代理（如 FlClash TUN 模式），部分游戏可能无法连接——关掉 TUN 或配置 Waydroid 绕过代理。

### 多窗口与 Niri

在 Niri 等动态平铺 Wayland 合成器下，Waydroid 窗口表现正常。可以使用 Niri 的窗口切换在 Waydroid 和桌面应用间跳转。

---

## 性能参考

测试平台：ThinkPad T480s · Intel UHD 620 (Kaby Lake-R) · 24GB RAM · Arch Linux LTS

| 场景 | 表现 |
|------|------|
| 2D 游戏（休闲、消除、棋牌） | 流畅 60fps |
| 轻量 3D 游戏 | 可玩 30-60fps |
| 大型 3D 游戏（原神、PUBG Mobile） | 不推荐，UHD 620 性能不足 |
| 日常 App 使用 | 流畅 |

> Waydroid 是容器，不是虚拟机——GPU 直通 Mesa 驱动，没有双层虚拟化开销。性能瓶颈主要在 GPU 能力上。

---

## 常见问题

### Q: `/dev/binder` 不存在怎么办？

检查内核配置：

```bash
zgrep CONFIG_ANDROID_BINDER /proc/config.gz
```

- 如果看到 `CONFIG_ANDROID_BINDER_IPC_RUST=y` → 按本指南用 mknod (主设备号 242)
- 如果没看到 → 需要安装 `binder_linux-dkms` (AUR)

### Q: `waydroid session start` 黑屏？

```bash
# 重启容器
sudo systemctl restart waydroid-container
sleep 3
waydroid session start
```

### Q: 应用闪退？

常见原因：
- 缺少 Google Play 服务（部分应用硬依赖 GApps）
- GPU 驱动问题：确认 `Mesa` 和 `vulkan` 驱动已安装
- 内存不足：Waydroid 默认会分配约 2GB RAM

### Q: 如何卸载？

```bash
sudo systemctl stop waydroid-container
sudo systemctl disable waydroid-container
sudo rm -rf /var/lib/waydroid
sudo rm -f /etc/tmpfiles.d/rust-binder.conf
sudo pacman -Rns waydroid
```

---

## 参考

- [Waydroid 官方文档](https://waydro.id/)
- [Waydroid Arch Wiki](https://wiki.archlinux.org/title/Waydroid)
- [Rust binder 内核驱动](https://github.com/archlinux/linux/blob/master/drivers/android/README.md)
- [binder_linux-dkms (AUR)](https://aur.archlinux.org/packages/binder_linux-dkms)（Rust binder 不可用时的备选方案）

---

## License

MIT
