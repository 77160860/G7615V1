# ZTE ZXHN G7615（ZX279132 / `zte_g7615`）ZWRT 编译与刷机指南
<img width="1834" height="1869" alt="image" src="https://github.com/user-attachments/assets/4dcb7eff-b208-4057-9556-5ef6f0563897" />

> 适用源码：`fxfall/ZWRT@next`（ImmortalWrt `openwrt-25.12`，Linux `7.3.10`）  
> 教程依据：[Issue #269 自动编译教程](https://github.com/fxfall/ZWRT/issues/269)、仓库 `docs/flashing/ttl-flash-g7615.md`、`docs/flashing/README.md`、`docs/build-and-packages/build-guide.md`  
> 配套配置文件：`configs/zte_g7615.config`

---

## 一、关键结论（先看这里）

1. **机型 Profile 为 `zte_g7615`，但 Subtarget 必须写 `zx279133`**。ZX279132（四核 A53）与 ZX279133（双核 A53）共用 `target/linux/zte/zx279133` 子目标，不存在 `CONFIG_TARGET_zte_zx279132`。
3. **首次上机必须先跑内存版，不可直接写闪存**。设备若仍为原厂 `U-Boot 2016.01-rc3`，`platform.sh` 会检查 `u-boot` MTD（`mtd0`）前 `0x280000` 字节中的 `U-Boot 2016.01` 字符串并**拒绝直刷 Syzygy UBI `sysupgrade.bin`**，以防软砖；落盘前须先刷入现代 **Syzygy `M6.16-OPEN` / `M6.17-OPEN` U-Boot**（详见第五节）。
3. **两条硬约束**：64-bit FIT 镜像 + `#conf@132SG` 配置节点；`3.3V` TTL 仅接 `TX/RX/GND`，严禁接 `VCC`、严禁擦写校准分区。

---

## 二、硬件规格与分区方案

| 项目 | 规格 |
| :--- | :--- |
| SoC | ZX279132（四核 Cortex-A53，250–1100 MHz） |
| 内存 / 闪存 | 512 MiB DDR（含 32 MiB WOE 预留）/ 256 MiB SPI-NAND |
| 网络 | 多制式自适应 10G PON + 1× 2.5G（`RTL8221B`）+ 3× 1G + 双 USB 3.0 |
| 无线 | MT7976CN / MT7916AN Wi-Fi 6（0-CPU WOE 已启用） |
| 运营商版本 | 联通 CU `vid=57` / 电信 CT `vid=91,141` / 移动 CMCC |

**Syzygy `prod-single-104` 分区表**（依据 `target/linux/zte/files/arch/arm64/boot/dts/zte/zx279132-zte-g7615.dts`，U-Boot 2025.01-m6.16 / M6.16-OPEN）：

| 分区 | 偏移与大小 | 属性 | 说明 |
| :--- | :--- | :--- | :--- |
| `u-boot` | `0x00000000` 3 MiB | RO | 引导程序 |
| `others` | `0x00300000` 2 MiB | RO | 原厂只读数据 |
| `parameter tags` | `0x00500000` 2 MiB | RO | CU（`vid=57`）/ CMCC 的 `paramtag`+BOSA 光校准 |
| `wlan` | `0x00700000` 2 MiB | RO | CT（`vid=91,141`）`paramtag`+BOSA 光校准；CU/CMCC 的 MT7916 无线校准 |
| `wlan_ext` | `0x00900000` 4 MiB | RO | CT 的 MT7916 无线校准 + `paramtag` |
| `kernel` | `0x00d00000` 12 MiB | 可写 | 64-bit FIT（`conf@132SG`） |
| `bootmeta` | `0x01900000` 1 MiB | RO | Syzygy 启动状态块 |
| `rootfs` | `0x01a00000` 104 MiB | 可写 | 单卷 `ubi0:rootfs`（SquashFS） |
| `rootfs_data` | `0x08200000` 125 MiB | 可写 | 独立 `ubi1:rootfs_data`（UBIFS） |
| `bbt_reserved` | `0x0ff00000` 1 MiB | RO | SPI-NAND 坏块表 |

前 5 个分区合计 **13 MiB 只读校准保护区**，与 `ttl-flash-g7615.md` 开头描述一致。CT（`vid=141`）的 `bob_GN28L95_gpon.bin` 与 `paramtag` 物理位于 `wlan` 分区尾部 `0x008c0208`。

> **文档差异提示**：官方 `docs/flashing/ttl-flash-g7615.md` 第四节仍保留旧 Scheme A 的分区描述（`kernel` 8 MiB @ `0x07700000` + `ubi` 128 MiB @ `0x07f00000`，以及 `usercfg`/`preplugin`/`oem_kernel1`/`oem_kernel2` 等原厂分区名），与当前 DTS 的 Syzygy 布局**不一致**，属旧布局残留，不可照搬其擦写命令；实际分区以进入内存版后 `cat /proc/mtd` 的输出为准。

---

## 三、编译配置

### 3.1 完整配置文件（`configs/zte_g7615.config`）

```text
# ==========================================
# ZWRT 编译配置 — ZTE ZXHN G7615 (ZX279132)
# 源码: fxfall/ZWRT @ next
# 说明: https://github.com/fxfall/ZWRT/issues/269
# 设备 ID: zte_g7615
# ==========================================

# 1. 目标平台与机型（必选，3 行）
# 注意: ZX279132 归属 subtarget zx279133，不要写成 zx279132
CONFIG_TARGET_zte=y
CONFIG_TARGET_zte_zx279133=y
CONFIG_TARGET_zte_zx279133_DEVICE_zte_g7615=y

# 2. ccache 编译缓存加速（CONFIG_CCACHE 依赖 CONFIG_DEVEL，两行必须同时写）
CONFIG_DEVEL=y
CONFIG_CCACHE=y

# 3. ZWRT 内置特色插件（按需取消注释）
CONFIG_PACKAGE_luci-app-zte-sqm=y
CONFIG_PACKAGE_luci-app-fwupdate=y
# CONFIG_PACKAGE_luci-app-zte-iptv=y
# CONFIG_PACKAGE_luci-app-prism=y
# CONFIG_PACKAGE_luci-app-flowproxy=y
# CONFIG_PACKAGE_dae=y
# CONFIG_PACKAGE_mcfast=y
# CONFIG_PACKAGE_luci-app-lxc=y
# CONFIG_PACKAGE_luci-theme-aerowrt=y

# 4. 常见官方 Feeds 软件与 kmod（按需取消注释，make defconfig 自动补齐依赖）
# CONFIG_PACKAGE_luci-app-mwan3=y
# CONFIG_PACKAGE_mwan3=y
# CONFIG_PACKAGE_luci-app-ksmbd=y
# CONFIG_PACKAGE_luci-app-cifs-mount=y
# CONFIG_PACKAGE_ntfs-3g=y
# CONFIG_PACKAGE_zram-swap=y
# CONFIG_PACKAGE_luci-app-dockerman=y
# CONFIG_PACKAGE_dockerd=y
# CONFIG_PACKAGE_kmod-usb-net-rtl8152=y
# CONFIG_PACKAGE_kmod-usb-net-rndis=y
# CONFIG_PACKAGE_kmod-usb-net-cdc-ncm=y
# CONFIG_PACKAGE_uqmi=y
# CONFIG_PACKAGE_umbim=y
# CONFIG_PACKAGE_kmod-nft-tproxy=y
# CONFIG_PACKAGE_kmod-nft-socket=y
# CONFIG_TARGET_ROOTFS_INITRAMFS=y

# ------------------------------------------
# 5. 第三方插件：luci-app-sing（sing-box LuCI 管理面板）
# 面板: https://github.com/77160860/luci-app-sing
# 核心: https://github.com/77160860/OpenWRT/tree/main/sing-box
#       1.15.0-r8 预编译 ARM64 二进制，须替换 packages feed 的 sing-box
# 前置: 见指南 3.5 节，需向 package/custom/ 注入面板与核心两个包
# ------------------------------------------
CONFIG_PACKAGE_luci-app-sing=y
```

### 3.2 配置要点

- **设备默认包已包含**：`luci-app-zte-sqm`、`kmod-mt7915e`、`kmod-mt7916-firmware`、`wpad-openssl`、`zte-wlan-caldata`、`kmod-zte-npu-pon`、`npu-qos`、`mtd`/`ubi-utils`/`nand-utils` 等，由 `target/linux/zte/zx279133/target.mk` 与 `image/pon-onus.mk` 自动拉入，无需重复声明。
- **默认已构建独立 initramfs FIT 镜像**（`ZTE_SEPARATE_INITRAMFS` 默认 y），无需开启 `CONFIG_TARGET_ROOTFS_INITRAMFS`。
- **ccache 避坑**：`CONFIG_CCACHE` 挂在 `if DEVEL` 下，漏写 `CONFIG_DEVEL=y` 会被 `make defconfig` 静默清除；CI 中须设 `CCACHE_COMPILERCHECK=content`、`CCACHE_MAXSIZE=4G`，缓存 key 用动态 `restore-keys` 增量回写。

### 3.3 GitHub Actions 自动编译

按 Issue #269 第 3 节新建轻量空仓库（不 Fork 源码库），目录结构：

```text
my-zwrt-build/
├── configs/
│   └── zte_g7615.config
└── .github/
    └── workflows/
        └── build-zwrt.yml
```

工作流关键参数：

- 克隆源码：`git clone --depth=1 -b next https://github.com/fxfall/ZWRT.git zwrt`
- 运行工作流时 `config_file` 填 `configs/zte_g7615.config`
- 产物收集路径：`zwrt/bin/targets/zte/zx279133`（固定，适用于全部 `zx279133` 子目标机型）
- 勾选 `all_kmods` 可另打包 `zwrt-kmods-packages.tar.zst` 供自建 `kmod` 源；勾选 `enable_ccache` 启用 `.ccache` + `dl` 双缓存

首次编译约 45–90 分钟，命中缓存后通常 15–25 分钟。

### 3.4 本地 Linux / WSL 编译

```bash
sudo apt update -y
sudo apt install -y ack antlr3 asciidoc autoconf automake autopoint binutils bison build-essential \
  bzip2 ccache clang cmake cpio curl device-tree-compiler ecj fastjar flex gawk gettext \
  gcc-multilib g++-multilib git gnutls-dev gperf haveged help2man intltool lib32gcc-s1 \
  libc6-dev-i386 libelf-dev libglib2.0-dev libgmp3-dev libltdl-dev libmpc-dev libmpfr-dev \
  libncurses-dev libpython3-dev libreadline-dev libssl-dev libtool libyaml-dev libz-dev \
  lld llvm lrzsz mkisofs msmtp nano ninja-build p7zip p7zip-full patch pkgconf python3 \
  python3-pip python3-ply python3-docutils python3-pyelftools qemu-utils re2c rsync scons \
  squashfs-tools subversion swig texinfo uglifyjs upx-ucl unzip vim wget xmlto xxd \
  zlib1g-dev zstd

git clone -b next https://github.com/fxfall/ZWRT.git
cd ZWRT
cp /path/to/zte_g7615.config .config
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
make download -j$(nproc)
make -j$(nproc) || make -j1 V=s
```

产物位于 `bin/targets/zte/zx279133/`，下载校验用 `sha256sums`、软件包清单见 `.manifest`。ARM64 Linux 宿主机可省略 `gcc-multilib`、`g++-multilib`、`lib32gcc-s1`、`libc6-dev-i386` 四个 x86 32 位兼容包。

### 3.5 添加第三方插件 `luci-app-sing` + 自定义 sing-box 核心

**配置已追加 `CONFIG_PACKAGE_luci-app-sing=y`，但还须注入两个包并移除内置同名包，共三步，缺一不可**：

1. 面板 `luci-app-sing` 不在 ZWRT 内置 `package/fxfall` 与 `fxfall/luci` feed 中；只写 `CONFIG_` 而不注入源码，`make defconfig` 会静默忽略该行。
2. 核心使用 [77160860/OpenWRT `sing-box/`](https://github.com/77160860/OpenWRT/tree/main/sing-box)（`PKG_VERSION:=1.15.0`、`PKG_RELEASE:=8`），而非 ZWRT 锁定 feed 中的 `immortalwrt/packages` 版（1.12.25 Go 源码编译）。
3. 必须删除 `package/feeds/packages/sing-box` 软链，否则自定义包与 feed 包同时定义 `Package/sing-box`，会造成重复包定义冲突。

**自定义核心要点**：该 Makefile 为预编译二进制封装，按 `$(ARCH)` 从 `https://github.com/77160860/proxy/releases/download/singbox/` 下载 `sing-box-arm64` 或 `sing-box-amd64`（ZX279133 的 `ARCH:=aarch64`，命中 ARM64）。`DEPENDS:=+ca-bundle +kmod-tun +kmod-inet-diag +kmod-netlink-diag`，安装 `/usr/bin/sing-box`、`/etc/config/sing-box`、`/etc/init.d/sing-box` 并创建 `/etc/sing-box/`。与面板完全兼容：面板 `core.sh` 检查 `/usr/bin/sing-box` 与 `/etc/init.d/sing-box`，`90-luci-app-sing` 会将 `workdir` 从 `/usr/share/sing-box` 迁至 `/etc/sing-box`，两者启动/校验参数一致。

**完整工作流**：本工作区已提供可直接使用的 `.github/workflows/build-zwrt.yml`（已整合下述三步、ccache 缓存、构建校验与 Release 发布），复制到自己构建仓库的 `.github/workflows/` 即可；触发时 `config_file` 填 `configs/zte_g7615.config`。以下为相对 Issue #269 模板的关键改动说明：

```yaml
      - name: Add custom feeds / plugins
        working-directory: zwrt
        run: |
          mkdir -p package/custom
          git clone --depth=1 https://github.com/77160860/luci-app-sing.git package/custom/luci-app-sing
          mkdir -p package/custom/sing-box/files
          curl -fsSL https://raw.githubusercontent.com/77160860/OpenWRT/main/sing-box/Makefile \
            -o package/custom/sing-box/Makefile
          curl -fsSL https://raw.githubusercontent.com/77160860/OpenWRT/main/sing-box/files/sing-box.conf \
            -o package/custom/sing-box/files/sing-box.conf
          curl -fsSL https://raw.githubusercontent.com/77160860/OpenWRT/main/sing-box/files/sing-box.init \
            -o package/custom/sing-box/files/sing-box.init
          # 注入实测 SHA256，避免 PKG_HASH:=skip 触发 FORCE 重复下载
          sed -i 's/^PKG_HASH:=skip$/PKG_HASH:=3ea6337378bf6f8329b677e425582b616995adffbfa7a2dc2863efe9d08978ec/' \
            package/custom/sing-box/Makefile

      - name: Update & install feeds
        working-directory: zwrt
        run: |
          ./scripts/feeds update -a
          ./scripts/feeds install -a
          # 用 1.15.0 预编译核心替换 packages feed 的 1.12.25 源码编译版
          rm -rf package/feeds/packages/sing-box
```

`./scripts/feeds install -a` 会生成 `feeds/luci/luci.mk`，满足面板 Makefile 中 `include $(TOPDIR)/feeds/luci/luci.mk` 的路径要求；`feeds update -a` 不会清除 `package/custom/` 下的实体目录。如需跟随核心上游更新，也可改用 sparse checkout（`git clone --depth=1 --filter=blob:none --sparse` 后 `sparse-checkout set sing-box` 并复制到 `package/custom/sing-box`）。

**本地 Linux / WSL 改动**（在 3.4 节 `git clone -b next` 之后、`make defconfig` 之前）：

```bash
mkdir -p package/custom
git clone --depth=1 https://github.com/77160860/luci-app-sing.git package/custom/luci-app-sing
mkdir -p package/custom/sing-box/files
curl -fsSL https://raw.githubusercontent.com/77160860/OpenWRT/main/sing-box/Makefile -o package/custom/sing-box/Makefile
curl -fsSL https://raw.githubusercontent.com/77160860/OpenWRT/main/sing-box/files/sing-box.conf -o package/custom/sing-box/files/sing-box.conf
curl -fsSL https://raw.githubusercontent.com/77160860/OpenWRT/main/sing-box/files/sing-box.init -o package/custom/sing-box/files/sing-box.init
sed -i 's/^PKG_HASH:=skip$/PKG_HASH:=3ea6337378bf6f8329b677e425582b616995adffbfa7a2dc2863efe9d08978ec/' package/custom/sing-box/Makefile

./scripts/feeds update -a
./scripts/feeds install -a
rm -rf package/feeds/packages/sing-box
make defconfig
```

**注意事项**

1. **哈希校验与资产更新**：上游 Makefile 设置 `PKG_HASH:=skip`、`PKG_NO_CHECKSUM:=1`（后者在 ZWRT 中无引用）。`PKG_HASH:=skip` 会使 `include/download.mk` 的 `check_download_integrity` 判定预期哈希不匹配，给下载文件附加 `FORCE` 规则导致每次构建重复下载 41.25 MiB，且不做完整性校验。本指南与工作流已注入实测 SHA256 `3ea6337378bf6f8329b677e425582b616995adffbfa7a2dc2863efe9d08978ec`（对应 `sing-box-arm64`，43,253,920 字节）；若自定义核心 Release 资产更新，须同步替换该哈希，否则 `make download` 将报哈希不匹配。
2. **体积与缓存**：`sing-box-arm64` 原始二进制为 43,253,920 字节（约 41.25 MiB），`dl/` 缓存会保存该文件；G7615 `rootfs` 分区为 104 MiB，编译后须核对 `sysupgrade.bin` 解压体积未超分区。预编译包免除 Go 编译，可显著缩短首次构建时间。
3. **架构限制**：仅支持 `aarch64` 与 `x86_64`；其余架构在 `Build/Prepare` 阶段直接报错 `当前架构不支持，无法编译sing-box！`。
4. 避免与 ZWRT 内置 `luci-app-prism`、`luci-app-flowproxy`、`dae`、`mcfast` 等代理组件同时启用，以防防火墙规则与透明代理端口冲突。
5. 若已刷机且暂不重编固件，可从 [luci-app-sing Releases](https://github.com/77160860/luci-app-sing/releases) 下载 `luci-app-sing_*.apk` 用 `apk add --allow-untrusted` 安装；但核心须另行匹配安装，且本指南涉及的是源码编译方案。

---

## 四、固件产物

当前源码 `include/version.mk` 中 `VERSION_DIST` 默认 `ZWRT`，故实际文件名为 `zwrt-` 前缀：

| 用途 | 文件名 |
| :--- | :--- |
| 内存引导测试包（64-bit FIT `conf@132SG`，兼容原厂与 Syzygy U-Boot） | `zwrt-zte-zx279133-zte_g7615-initramfs.itb` |
| 正式持久化包（Syzygy `prod-single-104`，需 Syzygy U-Boot） | `zwrt-zte-zx279133-zte_g7615-squashfs-sysupgrade.bin` |

> 官方 `ttl-flash-g7615.md` 第三节 TFTP 命令示例中的 `immortalwrt-` 前缀为旧命名残留，以实际 Release 文件名为准。

---

## 五、刷机步骤

# ZTE G7615 V1 (ZX279132) — ZWRT U-Boot 刷机教程（真机实测版）

> 适用范围：`fxfall/zwrt-uboot` 链式引导器路线，对应 Release `uboot-g7615-20261226-cb47a408`。
> 本文基于 2026-12-26 真机完整流程汇总：TTL 排障 → 探针版/正式版纯内存试跑 → 安装器体检与落盘 → 冷启验收，全部步骤已实机通过。
> 上游支持状态：G7615 V1 原为「🧪 编译与宿主仿真通过、待真机 TTL 内存首测」，本次真机已完成持久化落盘验证。

---

## 〇、先分清两套方案（严禁混用）

本项目存在两条**互不兼容**的 U-Boot 路线，刷机命令、分区布局和后续固件升级路径均不同：

| 维度 | 本教程：`zwrt-uboot` 链式引导器 | 另一条：Syzygy `M6.16-OPEN` |
| :--- | :--- | :--- |
| 引导分区 | 原厂 3 MiB `u-boot`，Stage-1/Stage-2 零改动，尾部双槽 | 替换为 Syzygy U-Boot 2025.01-m6.16 |
| MTD 布局 | **不变**（沿用原厂 14 分区） | `prod-single-104`（12M FIT kernel + 104M rootfs + 125M rootfs_data） |
| 持久化工具 | `zwrt-uboot-install-g7615 --flash` | Syzygy U-Boot 安装流程 |
| 后续固件 | ZWRT U-Boot WebUI / 原厂启动链 | `sysupgrade.bin` 写入 `prod-single-104` |

本教程只处理 `zwrt-uboot` 路线；若走 Syzygy 路线，请另见 `ZTE_G7615_ZWRT_编译与刷机指南.md`。

---

## 一、设备与产物核对

### 1.1 真机环境（实测信息）

| 项目 | 实测值 |
| :--- | :--- |
| 机型 / SoC | `vid=117-G7615` / `ZX279132@A53,1100MHZ` |
| 原厂 Stage-1 / Stage-2 | `U-Boot 2016.01-rc3 (Nov 15 2023)`，`versioninfo=U-Boot V2.0.5P1N11`，含 `bootzpon` |
| NAND | Micron SPI NAND `MT29F2G01ABAGDWB` 256 MiB（128 KiB 擦除块 / 2048 B 页 / 64 B OOB） |
| DDR | 496 MiB（ZWRT U-Boot 下显示 480 MiB，16 MiB 为保留内存） |
| 原厂 Env | `mtdpart=0x1, offset=0x280000, size=0x20000`（128 KiB），`Environment size: 676/131068` |
| 原厂 `bootcmd` | `setenv bootargs ... vid=117 ...;bootm 0x88000240#conf@132SG;` |
| 串口 | `115200 8N1`，`console=ttyAMA0,115200n8` |

> `product_vid=117` 不在 ZWRT 文档的 CU `57` / CT `91,141` / CMCC `155` 列表内，但安装器已将该 Stage-1 识别为 `ZX279132 CU V2.0.5P1N11 [real-HW verified]`，且 Env 偏移与 3 MiB 布局一致。

### 1.2 所需产物（统一来自 `uboot-g7615-20261226-cb47a408`）

| 文件名 | 大小 | 用途 |
| :--- | :--- | :--- |
| `u-boot-zwrt-g7615_probe.uimg` | 228,376 B (`0x37c18`) | 只读探针版，100% 锁死 Flash 写操作，首测必跑 |
| `u-boot-zwrt-g7615.uimg` | 246,096 B (`0x3c150`) | 正式版，TTL 内存试跑；安装器内嵌同一份 |
| `zwrt-uboot-install-g7615` | 925,600 B | 静态 ARM64 单文件安装器，在路由器 Linux 内落盘 |

下载：

```sh
BASE=https://github.com/77160860/G7615V1/releases/download/uboot-g7615-20261226-cb47a408
curl -fsSLO "$BASE/u-boot-zwrt-g7615_probe.uimg"
curl -fsSLO "$BASE/u-boot-zwrt-g7615.uimg"
curl -fsSLO "$BASE/zwrt-uboot-install-g7615"
```

**不要混用不同 Release tag 的 `.uimg` 与安装器。**

### 1.3 硬件与网络准备

- `3.3V` USB-TTL，仅接 **`TX` / `RX` / `GND`**，严禁接 `VCC`、严禁 5V；串口 `115200 8N1`、**硬件与软件流控全部关闭**。
- 电脑网线接路由器 LAN 口（实测接 LAN2 为 100M full-duplex），设静态 IP `192.168.1.100/24`，启动 TFTP 服务（如 tftpd64）并放行 UDP 69，把两个 `.uimg` 放进 TFTP 根目录。
- 先开串口窗口再**彻底断电 5 秒后冷启动**，连续敲回车/空格打断 `bootdelay=1`。

---

## 二、原厂 U-Boot 留底与网络验证

进入 `=>` 后先执行：

```text
printenv
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.100
ping 192.168.1.100
```

- **`printenv` 全文截图留底**，重点保存 `bootcmd`、`mtdparts`、`ethact`、`ethaddr`。
- `ping` 返回 `host 192.168.1.100 is alive` 即网络可用；开机日志中的 `Net: No ethernet found.` 只是早期初始化打印，不代表 TFTP 不可用。
- 本机原厂 U-Boot **没有 `tftpboot` 命令**，必须用 `tftp`（参数语法相同）；`help bootm` 确认支持 `start` / `loados` / `go` 子命令，且有 `dcache` / `icache`。

---

## 三、TTL 纯内存试跑（0 字节写 Flash，断电即恢复）

### 3.1 探针版（必做第一步）

```text
tftp 0x89200000 u-boot-zwrt-g7615_probe.uimg
bootm start 0x89200000
bootm loados
dcache flush
icache flush
go 81000000 httpd
```

**关键约束**：

1. **必须执行 `bootm loados`**：它把 `0x89200000+0x40` 起的载荷搬到入口 `0x81000000`。漏掉这一步会直接跳到无效内存，串口报 `enter do_sync exception...` 并挂死（不是硬件故障，断电即恢复）。可用 `md 81000000 4` 抽查非全零/全 FF 的指令字。
2. **TFTP 地址必须是 `0x89200000`**，严禁 `0x81000000`（入口自覆盖）。
3. 校验 `Bytes transferred = 228376 (37c18 hex)`、`Data Size: 228312 Bytes`、`Verifying Checksum ... OK`。
4. 本机属原厂 V2.0.x，收尾用 `go 81000000 httpd`；若该路径无响应可试 `bootm go httpd`。
5. 全程**不执行 `saveenv`**，不改 `bootcmd` / `mtdparts`。

**实测验收输出**：

```text
U-Boot 2026.10-gcb47a408433c (Dec 26 2026 - 07:06:23 +0000)
DRAM:  480 MiB
g7615 ZX279132 [PROBE-RO] (2026.10-gcb47a408433c, ..., EL3, mode=httpd-auto)
SPI-NAND (PROBE-RO 100% WRITE-LOCKED [0x00000000..0x00000000), tail_bbt=yes-locked): MT29F2G01ABAGD (2c:24:2c, 256 MiB, timing=0x00000889)
PSCI SRAM: VERIFIED (11984 B from dram 0x9ed34d70, zte-psci-v1, sha256=65c8da7396fb9f88...)
Net:   eth0: ethernet@19000000
zx_eth: lan1 Direct-SoC (RTL8221B@0x1 0x1cc849 XMAC1 hw=6)
zx_eth: active ports mask=0x4 (lan1=down lan2=UP lan3=down lan4=down)
g7615 ZX279132 [PROBE-RO] httpd [BACKGROUND] @ http://192.168.1.1:80 & http://failsafe.lan/
Services: HTTP(:80 ON) | DHCP(:67 ON .100..107) | Telnet(:23 ON) | DNS(:53 ON) | UDP(:37541)
G7615-PROBE>
```

电脑打开 `http://192.168.1.1` 或 `http://failsafe.lan/` 应能看到恢复界面。`lan1=down` 仅因网线插在 LAN2，2.5G 控制器 `RTL8221B` 已被正确识别。

### 3.2 正式版（仍为 0 写入）

断电重启回原厂 `=>`，仅把第一行换为正式版：

```text
tftp 0x89200000 u-boot-zwrt-g7615.uimg
bootm start 0x89200000
bootm loados
dcache flush
icache flush
go 81000000 httpd
```

校验 `Bytes transferred = 246096 (3c150 hex)`、`Data Size: 246032 Bytes`；横幅应为 `g7615 ZX279132`（**不带 `[PROBE-RO]`**），WebUI 同样可访问。

---

## 四、安装器落盘

### 4.1 上传安装器

```sh
curl -fsSLO https://github.com/77160860/G7615V1/releases/download/uboot-g7615-20261226-cb47a408/zwrt-uboot-install-g7615
scp zwrt-uboot-install-g7615 root@192.168.1.1:/tmp/
```

若原厂系统未开 SSH，Telnet 登录后让路由器自行从电脑 TFTP 拉取（电脑 IP 需与路由可达，例如 `192.168.0.100`）：

```sh
cd /tmp && tftp -g -r zwrt-uboot-install-g7615 192.168.0.100
chmod +x /tmp/zwrt-uboot-install-g7615
ls -l /tmp/zwrt-uboot-install-g7615    # 必须为 925600 字节
```

> 若向 `192.168.1.100` 拉取报 `tftp: sendto: Permission denied`，多为源/目的 IP 或防火墙问题，改用可达的 TFTP 服务器地址即可。

### 4.2 核对 MTD 与 DT compatible

```sh
cat /proc/mtd
```

原厂分区表中 `mtd1: 00300000 00020000 "u-boot"` 即 3 MiB / 128 KiB 擦除块，与安装器自动探测条件匹配；`parameter tags`、`wlan`、`usercfg`、`preplugin` 等只读校准区不会被安装器触碰。

原厂内核 `/proc/device-tree/compatible` 为 SoC 级 `zte,132s`，而安装器编译时的板级目标是 `zte,g7615`，因此**必须加 `--force-board`** 仅跳过这一项检查（不是刷错机型；已在探针/正式版横幅、`vid=117-G7615`、Stage-1 `132s`、3 MiB `u-boot` 多处交叉确认）。其余 6 重门禁照常执行。

### 4.3 只读体检（0 写入）

```sh
/tmp/zwrt-uboot-install-g7615 --check --force-board
```

**实测通过输出（可作参照）**：

```text
WARNING: Running board DT compatible 'zte,132s' != installer target 'zte,g7615'!
=== ZWRT Single-Binary U-Boot Installer (g7615 / zx279132) ===
Target MTD : /dev/mtd1 (name='u-boot', size=3072 KiB, erase=128 KiB, page=2048 B, rw=YES, bad_blks=0)
Layout     : 3m (Slot A=0x1c0000, Slot B=0x220000, Env=0x280000[128 KiB], CfgPool=0x2a0000[384 KiB])
Stock Boot : S1='132s'(73728 B, k1024=1), S2='132s'@0x020000..0x1c0000 (headroom=0 KiB), go_cmd=1, bootzpon=1
Stock Env  : CRC32=0x33bf42f9 (21 vars), jump='go 81000000 wps', slots=virgin-0xff, cfg_pool=empty-0xff
Payload    : 'ZWRT-2026.10-g7615' (246096 B, headroom=16048 B, ip=192.168.1.1, hcrc=0x5ed0eb94 dcrc=0xa54d7daa)
Cur SHA256 : 552d7c9579535124d8120684d95954ca7258cf4fa2d2c34ea8f82277d0a931da
Bootzpon   : VERIFIED 22B dispatch hook (stock-ready) | S1=ZX279132 CU V2.0.5P1N11 [real-HW verified] (k1024@0x11300, BTL#=UNLOCKED, s2_hdr=K=0x80-MATCH)
str@0x069270(blk 0x060000), cmd@0x08c018+rela@0x093898(blk 0x080000), VA 0x88048a70->0x88048a80 (Blk0 & sig-tail<0x40800 untouched)
[CHECK PASS] Audit succeeded cleanly (read-only mode, 0 bytes written).
Ready to install (auto 22B bootzpon hook + env o/ub_a/ub_b/bootdelay=3): run `/tmp/zwrt-uboot-install-g7615 --flash --reboot`.
```

除首行 `WARNING` 外，出现任何 `FAIL-CLOSED` 或 `WARNING ... hook proof failed` 均须立即停止，不可用 `--force-bootzpon` 强推。

### 4.4 正式写入

```sh
/tmp/zwrt-uboot-install-g7615 --flash --force-board
```

`--force-board` 每次调用都要带。建议**不加 `--reboot`**，以便先拉回备份。完整流程 4 段：

1. `[1/4] Writing & verifying full boot backup -> /tmp/zwrt-boot-backup-g7615-<时间戳>.bin`，`[OK] Backup verified (3072 KiB, sha256=...)`；
2. `[2/4] Programming in power-fail-safe order (Slot B -> Slot A -> Env -> S2 Str -> S2 Ptr)`，每块擦写后读回比对；
3. `[3/4] Full-partition read-back verification` → `[OK] 100% byte-for-byte verified (3072 KiB, ...)`；
4. `[4/4] DONE! ZWRT U-Boot + 22B bootzpon hook + env (ub_a/ub_b/o/bootdelay=3) installed!`。

写入期间严禁断电；写栅栏保证 `[0x000000 .. 0x1c0000)` 及 Block 0、签名尾 `<0x40800` 不被修改。

### 4.5 拉回备份并重启

```sh
scp root@192.168.1.1:'/tmp/zwrt-boot-backup-*.bin' ./
```

确认本地备份正好 **3,145,728 B（3 MiB）** 后重启：

```sh
sync && reboot
```

---

## 五、刷后验收与日常使用

1. **冷启链路**：原厂一阶段 → `U-Boot 2026.10-gcb47a408` 链式引导 → 原有 Linux 正常启动。
2. **进入 WebUI 恢复模式**（任选其一）：
   - 开机 5 秒 LOS 红灯规律闪烁窗口内轻按机身任意恢复键（看到 80ms 急闪即松手）；
   - 5 秒窗口内插着网线时向 UDP `:37541` 发拦截包，免按键；
   - TTL 串口在 5 秒窗口内按回车/空格，或进入 CLI 后执行 `httpd`；
   - 浏览器访问 `http://192.168.1.1` 或 `http://failsafe.lan/`，内置 HTTP + DHCP + DNS + Telnet。
3. **双槽自更新验证**：在二段 CLI 执行 `zwrtip 192.168.0.1` 或在 WebUI 执行双槽 `B+A` 自更新，确认落盘正常。

---

## 六、回退与救砖

原厂 Stage-1/Stage-2 一字节未改，安装器已把原厂 `bootcmd` 备份至 Env 变量 `ub_orig_bootcmd`，因此可无损还原。

**方法 A（推荐）：单次绕过二段直启原系统，再卸载**

在原厂一阶段 U-Boot 倒计时第一时间打断：

```text
printenv ub_orig_bootcmd
printenv bootcmd
run ub_orig_bootcmd
```

进入原厂 Linux 后：

```sh
/tmp/zwrt-uboot-install-g7615 --uninstall --force-board
# 或按刷机前留底的 3 MiB 备份精确回滚
/tmp/zwrt-uboot-install-g7615 --rollback /tmp/zwrt-boot-backup-*.bin --force-board
```

**方法 B：原厂串口永久还原 Env**（二段与系统均进不去时）

```text
setenv bootcmd "${ub_orig_bootcmd}"
printenv bootcmd
saveenv
reset
```

务必保留双引号，防止含分号的命令被截断执行；`printenv bootcmd` 核对与原厂一致后再 `saveenv`。

**方法 C：TFTP 还原原厂 Env 扇区**（兜底）

3m 布局下将备份中的 Env 区间 `0x280000`、长度 `0x20000` 擦写还原（对应内存 `0x89480000` 起，具体地址按 `tftpboot` 载入基址换算）。

---

## 七、常见问题速查

| 现象 | 原因与处理 |
| :--- | :--- |
| TTL 完全无输出 | 依次查：USB-TTL `TX-RX` 短接回显 → 关闭流控 → 先开串口再断电冷启动 → 保持 GND 不动对调 TX/RX → 万用表测 4 触点电压定位 TX（约 1.8V 抖动） |
| `Unknown command 'tftpboot'` | 原厂 U-Boot 2016.01 无此命令，改用 `tftp` |
| `enter do_sync exception...` | 漏执行 `bootm loados`，载荷未搬到 `0x81000000`；断电重来并补齐该步 |
| `tftp: sendto: Permission denied` | 路由器 Linux 到 TFTP 服务器的 IP/防火墙不通；换可达服务器地址（如 `192.168.0.100`） |
| `DT compatible 'zte,132s' != 'zte,g7615'` | 原厂 DT 仅含 SoC 级 compatible；加 `--force-board` 后核对其余门禁 |
| 开机 `Net: No ethernet found.` | 仅为早期初始化打印，`ping` 通即可正常 TFTP |
| `DRAM: 480 MiB` | 比原厂 496 MiB 少 16 MiB，为 ZWRT/PSCI 保留内存，属正常 |

---

## 八、参数速查与红线

| 参数 | 用途 |
| :--- | :--- |
| `--check` | 默认只读体检，0 写入 |
| `--flash [--ip 192.168.x.1] [--reboot]` | 备份 + 断电安全写序 + 逐字节校验；自定义恢复 IP、校验后重启 |
| `--uninstall` | 擦除双槽并还原原厂 `bootcmd` / `bootzpon` |
| `--rollback <backup.bin>` | 从 3 MiB 备份恢复 Slot A/B 与 Env |
| `--export-uimg <out>` | 从安装器抽出内嵌 `.uimg`（只读 MTD 亦可用） |
| `--mtd /dev/mtdX` | 自动探测失败时手动指定引导分区 |
| `--force-board` | 仅跳过 DT compatible 检查，用于原厂内核 |

**五条红线**：① 仅在路由器 Linux 用户态运行安装器，不能在 U-Boot CLI 下运行；② 写入期间严禁断电；③ 重启前必须拉回 3 MiB 备份；④ 任何 `FAIL-CLOSED` 立即停止，不盲目 `--force-board` / `--force-bootzpon`（本教程仅在确认 `zte,132s` 原厂 DT 后放行 compatible 一项）；⑤ 本路线与 Syzygy `M6.16-OPEN` / `prod-single-104` 不可混用。
