# 树莓派 5 用 USB 硬盘启动飞牛 OS（fnOS）· 启动补丁

> 解决飞牛 OS 树莓派 5 镜像刷到 USB 硬盘后卡在 `Waiting for root device PARTUUID=...` 无法开机的问题。
> **只改 boot 分区，不动系统本体；随时可回退。**

| 项目 | 内容 |
|---|---|
| 适用硬件 | 树莓派 5（BCM2712 + RP1），系统装在 USB SSD / 移动硬盘 |
| 适用镜像 | `fnos_Mainland-PE_arm_1.2.1011_bcm27xx_3137.img`（内核 `6.18.18.c1188-trim`）；**必须使用此版本，不要用官网最新版** |
| 镜像下载 | [v1.0.0 Release · 1.9 GB](https://github.com/getabear/fnos-rpi5-usb-fix/releases/download/v1.0.0/fnos_Mainland-PE_arm_1.2.1011_bcm27xx_3137.img.gz)（[Release 页面](https://github.com/getabear/fnos-rpi5-usb-fix/releases/tag/v1.0.0)） |
| 镜像校验 | 见 [IMAGE_SHA256.txt](IMAGE_SHA256.txt)（`.img.gz` 的 SHA256：`3d6f4d83c0d53c3f75a2e1472e3a5b5f2133d4fac429d7493ec69bd17fc5de6d`） |
| 现象 | 开机卡在 `Waiting for root device PARTUUID=4f262d1c-02...` |
| 补丁大小 | 约 1.5 MB（3 个文件） |
| 一键让 AI 帮忙 | 见 [AI-INSTALL.md](AI-INSTALL.md) |

---

## 为什么需要这个补丁

两个故障叠加，缺一不可：

1. **RP1 设备树节点名对不上**：内核 `rp1_pci` 按名字找 `rp1_nexus`，飞牛的 dtb 里叫 `rp1`；兜底 overlay 又引用了不存在的 `clk_rp1_xosc`，导致 `probe failed with error -22`，RP1 下的 USB / 网卡 / 串口全部没创建出来。
   → 补丁把 `rp1` 改名为 `rp1_nexus`，并同步 `__symbols__` / `aliases` 里约 217 处路径。
2. **USB 控制器驱动是模块（`=m`），而系统盘就在 USB 上**：`dwc3.ko` 躺在 rootfs 里，加载它要先挂 rootfs，挂 rootfs 又要先有 USB —— 经典「钥匙锁在门里」，且镜像不带 initramfs。
   → 补丁附带一个 1.4 MB 的最小 initramfs（busybox + `roles.ko` + `dwc3.ko` + `/init`），开机时提前把 USB 驱动装好。

---

## 三步安装（零基础可照做）

### 准备
- 树莓派 5 + **官方 5V/5A 电源**
- USB 硬盘 / SSD（建议 ≥64G，**会被清空**）+ Windows 电脑 + 网线

> ⚠️ **镜像版本必须锁死**：本补丁只适配 `fnos_Mainland-PE_arm_1.2.1011_bcm27xx_3137.img.gz`（内核 `6.18.18.c1188-trim`）。
> 下载其它版本（含官网更新版）时，initramfs 里的内核模块与内核版本对不上，补丁会失效、依然开不了机。
> 请从本仓库 [v1.0.0 Release](https://github.com/getabear/fnos-rpi5-usb-fix/releases/tag/v1.0.0) 下载 `.img.gz`，按 [IMAGE_SHA256.txt](IMAGE_SHA256.txt) 核对 SHA256，一致再解压刷盘。

- 用 **Raspberry Pi Imager（官方）** 把飞牛镜像刷进 USB 硬盘：
  `Device 选 Raspberry Pi 5` → `OS 拉到底选 Use custom` → 选解压后的 `.img` → `Storage 认准 USB 硬盘` → `OS customization 选 NO` → 确认擦除写入 → `Write Complete`
- 刷完后 Windows 会多出一个小小的 `boot` 盘（如 E: / F:）。**只看到这个小盘是正常的**，剩下的 Linux 分区 Windows 看不懂，别格式化。

### 第 1 步：备份
把 `boot` 盘里原来的 `config.txt` 复制一份，改名为 `config.txt.bak`。

### 第 2 步：放入 3 个文件
把本仓库根目录的这 3 个文件**复制到 `boot` 盘根目录**（不是任何子文件夹）：

| 文件 | 操作 | 说明 |
|---|---|---|
| `bcm2712-rpi-5-b.dtb` | **覆盖** | 节点改名版 |
| `initramfs-dwc3.cpio.gz` | **新增** | 最小 initramfs，提前加载 USB 驱动 |
| `config.txt` | **覆盖** | 相对原版增加 `enable_uart=1`、`uart_2ndstage=1`、`initramfs initramfs-dwc3.cpio.gz followkernel` |

> 弹「替换文件」确认框时点「替换」。放完核对 `boot` 盘根目录能看到这 3 个文件 + `config.txt.bak`，然后点「安全弹出硬件」。

### 第 3 步：开机
USB 硬盘插树莓派 5 **蓝色 USB 3.0 口** → 接网线 → **最后插电源** → 等 2~3 分钟 → 路由器后台找到新设备，浏览器访问按飞牛提示设置管理员账号。

---

## 一键让 AI 帮忙安装

不想自己核对文件名？把 [AI-INSTALL.md](AI-INSTALL.md) 里的「一键提示词」整段复制给你常用的 AI（WorkBuddy / Cursor / Claude 等）。它会引导你从 Gitee 或 GitHub 取补丁、一步步核对文件名和目录、最后逐条自检。

**安全设计：AI 只做引导和核对，不替你动硬盘。** 选盘和覆盖必须由你本人确认后亲手完成，避免误伤电脑系统盘。

---

## 校验文件完整性

下载后建议核对 SHA256，内容见 [SHA256SUMS](SHA256SUMS)：

```bash
# Linux / Git Bash
sha256sum -c SHA256SUMS
```

```powershell
# Windows PowerShell
Get-FileHash bcm2712-rpi-5-b.dtb, initramfs-dwc3.cpio.gz, config.txt -Algorithm SHA256

# 校验下载的镜像（与 IMAGE_SHA256.txt 比对）
Get-FileHash fnos_Mainland-PE_arm_1.2.1011_bcm27xx_3137.img.gz -Algorithm SHA256
```

---

## 回退

本补丁只改 boot 分区，没动 rootfs、没改内核，随时能退回原样：

1. 删除 `config.txt` 里 `initramfs initramfs-dwc3.cpio.gz followkernel` 这一行（如不需要串口调试，也可删 `enable_uart=1`、`uart_2ndstage=1`）；
2. 用 [rollback/bcm2712-rpi-5-b.dtb.bak](rollback/bcm2712-rpi-5-b.dtb.bak) 覆盖回 `bcm2712-rpi-5-b.dtb`；
3. 删除 `initramfs-dwc3.cpio.gz`，重启。
   或者直接把 [rollback/config.txt.bak](rollback/config.txt.bak) 覆盖回 `config.txt`。

---

## 常见问题

**Q：还是卡在 `Waiting for root device`，怎么查？**
按顺序核对三条：
1. 3 个文件是不是在 `boot` 盘**根目录**；
2. 两个同名文件是不是真的**覆盖成功**（文件名一个字母都不能差）；
3. 是不是插在**蓝色 USB 3.0 口**、用的是**官方 5V/5A 电源**。

**Q：以后飞牛系统升级了会不会失效？**
会。系统更新可能覆盖 boot 分区的 dtb / config.txt，导致再次无法开机。保留本仓库，升级后起不来就照第 2 步重新放入 3 个文件。

**Q：为什么官方说支持树莓派，还会踩这个坑？**
该镜像的 `sdhci-brcmstb` 是内建的，插 SD 卡能直接启动；而 `dwc3` 编成了 `=m` 且不带 initramfs，说明 USB 盘作 root 不是主要验证路径；同时内核与 dtb 的 RP1 命名来自不同来源。详见技术复盘文档。

---

## 说明

这是**非官方补丁**，修改的是启动分区，不修改飞牛系统本体。刷盘会清空目标 USB 硬盘，请提前备份数据。适用于上述指定镜像版本；若飞牛后续更新内核或 dtb，需要重新验证补丁兼容性。
