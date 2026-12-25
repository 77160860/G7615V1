# ZTE ZXHN G7615（ZX279132 / `zte_g7615`）ZWRT 编译与刷机指南

> 适用源码：`fxfall/ZWRT@next`（ImmortalWrt `openwrt-25.12`，Linux `7.3.10`）  
> 教程依据：[Issue #269 自动编译教程](https://github.com/fxfall/ZWRT/issues/269)、仓库 `docs/flashing/ttl-flash-g7615.md`、`docs/flashing/README.md`、`docs/build-and-packages/build-guide.md`  
> 配套配置文件：`configs/zte_g7615.config`

---

## 一、关键结论（先看这里）

1. **机型 Profile 为 `zte_g7615`，但 Subtarget 必须写 `zx279133`**。ZX279132（四核 A53）与 ZX279133（双核 A53）共用 `target/linux/zte/zx279133` 子目标，不存在 `CONFIG_TARGET_zte_zx279132`。
2. **该机型适配状态为 🔵 测试中**，采用 **Syzygy `prod-single-104` 双 UBI** 持久化方案；`sysupgrade.bin` 与 `initramfs.itb` 均会生成。
3. **首次上机必须先跑内存版，不可直接写闪存**。设备若仍为原厂 `U-Boot 2016.01-rc3`，`platform.sh` 会检查 `u-boot` MTD（`mtd0`）前 `0x280000` 字节中的 `U-Boot 2016.01` 字符串并**拒绝直刷 Syzygy UBI `sysupgrade.bin`**，以防软砖；落盘前须先刷入现代 **Syzygy `M6.16-OPEN` / `M6.17-OPEN` U-Boot**（详见第五节）。
4. **两条硬约束**：64-bit FIT 镜像 + `#conf@132SG` 配置节点；`3.3V` TTL 仅接 `TX/RX/GND`，严禁接 `VCC`、严禁擦写校准分区。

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

### 5.1 准备与安全检查

1. **串口硬件**：`3.3V` USB 转 TTL 模块（CH340 / CP2102 / FT232），仅接 `TX`、`RX`、`GND` 三根线，**严禁接 `VCC`、严禁 5V 电平**。
2. **串口参数**：`115200 8N1`，硬件与软件流控均为 `None`（PuTTY / MobaXterm / minicom）。
3. **网络**：电脑网线直连设备 LAN 口，静态 IP `192.168.1.100/24`；启动 TFTP 服务端（Windows 用 Tftpd64），放入 `*-initramfs.itb`，防火墙放行 **UDP 69**。
4. **备份**：进系统后备份全部只读校准分区到电脑留存。

### 5.2 阶段一：TTL + TFTP 内存引导（不写闪存）

上电时串口中断进入 U-Boot 命令行，执行：

```text
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.100
setenv initrd_high 0x8f800000
tftpboot 0x88000000 <实际文件名>-initramfs.itb
bootm 0x88000000#conf@132SG
```

- **此阶段切勿执行 `saveenv`**，也不要修改原厂 `mtdparts` / `bootcmd`。
- 原厂 `bootzpon` 每次冷启动都会校验并恢复 `bootcmd`，直接改 `bootcmd` 无法持久化；但自定义宏变量（如 `owrt`）不会被清除。仅在确认内存版正常且需反复调试时，可保存：

```text
setenv owrt 'setenv ipaddr 192.168.1.1; setenv serverip 192.168.1.100; setenv initrd_high 0x8f800000; tftpboot 0x88000000 <实际文件名>-initramfs.itb; bootm 0x88000000#conf@132SG'
saveenv
```

之后在 U-Boot 中执行 `run owrt` 即可一键引导；断电重启仍恢复原厂系统。

### 5.3 阶段二：进入系统后核对与备份

```text
cat /proc/mtd
```

核对分区布局与本指南第二节一致，并将 `u-boot`、`others`、`parameter tags`、`wlan`、`wlan_ext`、`bootmeta`、`bbt_reserved` 等只读分区完整备份。默认登录：`http://192.168.1.1`，用户 `root`，默认密码为空；首次登录请立即设置管理密码与无线 WPA 加密。

### 5.4 阶段三：持久化刷入闪存

**前置条件**：设备必须已刷入现代 **Syzygy `M6.16-OPEN` / `M6.17-OPEN` U-Boot**（`prod-single-104` 布局）。`platform.sh` 的 `zte_dual_ubi_check_bootloader` 会读取 `u-boot` MTD 前 `0x280000` 字节；若检出 `U-Boot 2016.01` 且未检出 `U-Boot 202[4-9].*` 或 `M6.[0-9]*-OPEN`，将拒绝 Syzygy UBI `sysupgrade.bin` 写入。

> ZWRT 仓库文档**未提供 Syzygy U-Boot 本身的具体写入命令**（该引导器由 Syzygy 项目维护），请按 Syzygy 项目对应机型的官方说明完成 U-Boot 安装后再继续；本步骤不可跳过或凭猜测执行。

确认引导器后，在内存版系统中执行：

```bash
sysupgrade -n /tmp/<实际文件名>-squashfs-sysupgrade.bin
```

`-n` 表示不保留旧配置。等待自动重启，首次冷启动完成后再次核对分区与 Wi-Fi / PON / USB 状态。

### 5.5 后续 OTA 升级

配置中已启用 `CONFIG_PACKAGE_luci-app-fwupdate=y`。在 LuCI 固件升级插件中将目标仓库设为自己的 `<用户名>/<仓库名>`，后续 Actions 发布新 Release 后可在网页端检测并一键升级。注意 `kmod` 与当次内核 `vermagic` 强绑定，升级后如需额外内核模块，请勾选 `all_kmods` 自建软件源。

---

## 六、安全红线与排障

### 六条红线

1. 严禁 5V 电平、严禁接 `VCC` 电源脚；只接 `TX/RX/GND`。
2. 串口统一 `115200 8N1`、流控 `None`。
3. 严禁擦写 `u-boot`、`others`、`parameter tags`、`wlan`、`wlan_ext`、`bootmeta`、`bbt_reserved`。CU/CMCC 的 `paramtag`+BOSA 光校准在 `parameter tags`、MT7916 校准在 `wlan`；CT（`vid=91,141`）的 `paramtag`+BOSA 光校准在 `wlan`（`bob_GN28L95_gpon.bin` 位于 `0x008c0208`）、MT7916 校准在 `wlan_ext`，以上均不可擦。
4. 首次上机先跑 `initramfs.itb` 内存版、备份校准分区，再考虑写闪存。
5. 切勿跨机型照搬擦写命令或混用 `initramfs.itb`（ZX279132 强制 64-bit FIT `#conf@132SG`，混用会触发 `do_sync exception` 崩溃）。
6. 原厂 U-Boot 下不得强刷 `sysupgrade.bin`，须先装 Syzygy U-Boot。

### 常见排障

| 现象 | 原因与处理 |
| :--- | :--- |
| TFTP 一直显示 `T T T` 超时 | 电脑防火墙未放行 UDP 69，或 IP / 网线直连口不对；确认 `192.168.1.100/24` 与 `serverip` |
| `bootm` 后 `do_sync exception` | 镜像不是 64-bit FIT 或漏写 `#conf@132SG`；改用本机型 `*-initramfs.itb` |
| 修改 `bootcmd` 后重启失效 | 原厂 `bootzpon` 自愈覆回；改用自定义宏 `owrt`，不要改 `bootcmd` |
| `sysupgrade` 被拒绝 | `zte_dual_ubi_check_bootloader` 在 `u-boot` MTD 检测到原厂 `U-Boot 2016.01` 且无 Syzygy 标记；须先安装 Syzygy `M6.16-OPEN` / `M6.17-OPEN` U-Boot |
| 光口无法注册 | 校准分区被擦写；从备份恢复对应分区，无法自行恢复需返厂/编程器重写 |

---

## 七、参考来源

- [fxfall/ZWRT Issue #269](https://github.com/fxfall/ZWRT/issues/269)：自动化编译、ccache、插件与 kmod 源教程（文中内核版本 `7.3.8` 为当时版本，当前 `next` 分支已为 `7.3.10`）
- `fxfall/ZWRT@next`：`README.md`、`docs/flashing/README.md`、`docs/flashing/ttl-flash-g7615.md`、`docs/build-and-packages/build-guide.md`
- 源码权威定义：`target/linux/zte/zx279133/target.mk`、`target/linux/zte/image/pon-onus.mk`（`Device/zte_g7615`）、`target/linux/zte/image/Config.in`、`target/linux/zte/files/arch/arm64/boot/dts/zte/zx279132-zte-g7615.dts`（分区表）、`target/linux/zte/base-files/lib/upgrade/platform.sh`（升级检测）、`include/version.mk`（镜像前缀）

> 状态说明：`zte_g7615` 当前为 **🔵 测试中**，并非「🟢 已验证」；上新闪存前请充分完成内存版测试与分区备份。
