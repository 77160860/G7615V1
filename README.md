# ZTE ZXHN G7615 V1（ZX279132）ZWRT 固件与 U-Boot 指南
<img width="1834" height="1869" alt="image" src="https://github.com/user-attachments/assets/4dcb7eff-b208-4057-9556-5ef6f0563897" />

本仓库是 **ZTE ZXHN G7615 V1** 的 GitHub Actions 构建仓库：自动编译并发布 **ZWRT 固件**与 **zwrt-uboot 引导器 + 单文件安装器**，同时收录该机型完成实机验证的刷机、回退流程。

| 项目 | 说明 |
| :--- | :--- |
| 目标设备 | ZTE ZXHN G7615 V1（`ZX279132`，四核 Cortex-A53，512 MiB DDR / 256 MiB SPI-NAND） |
| 固件源码 | [`fxfall/ZWRT`](https://github.com/fxfall/ZWRT) `master`，子目标 `zte/zx279132`，设备 `zte_g7615` |
| 引导源码 | [`fxfall/zwrt-uboot`](https://github.com/fxfall/zwrt-uboot) `main`（U-Boot 2026.10） |
| 固件配置 | [`configs/zte_g7615.config`](configs/zte_g7615.config) |
| 产物发布 | 本仓库 Releases |

> **阅读路径**：只想刷机 → 直接看 [五、刷机流程](#五刷机流程)；想改配置或重编 → 看 [三、固件构建](#三固件构建) 与 [四、zwrt-uboot 构建](#四zwrt-uboot-构建)。

---

## 一、仓库结构

```text
G7615V1/
├── configs/
│   └── zte_g7615.config                    # ZWRT 固件编译配置
├── .github/
│   ├── patches/
│   │   └── uboot-test-denali-fix.patch     # 上游 zwrt-uboot 宿主机测试断言修复（幂等）
│   └── workflows/
│       ├── Build ZWRT Firmware (ZTE G7615).yml   # ZWRT 固件 CI
│       ├── build-zwrt-uboot-g7615.yml            # zwrt-uboot 引导器 CI
│       └── Auto-Clean.yml                        # 每日清理旧 Release 与工作流记录
└── README.md
```

| 工作流 | 触发方式 | 产物 Release tag |
| :--- | :--- | :--- |
| **Auto-Clean** | 每日 `06:06`（Asia/Shanghai）定时；也可手动 | —（清空全部旧 Release 与旧运行记录） |
| **Build ZWRT Firmware (ZTE G7615)** | Auto-Clean 完成后自动触发；或手动 `Run workflow` | `zwrt-<YYYYMMDD>-<源码短 SHA>` |
| **Build ZWRT U-Boot (ZTE G7615)** | Auto-Clean 完成后自动触发；或手动 `Run workflow` | `uboot-g7615-<YYYYMMDD>-<源码短 SHA>` |

> **注意**：Auto-Clean 会删除仓库内的全部历史 Release。需要长期保留的固件或 U-Boot 安装器，请在每次构建完成后及时下载到本地。

---

## 二、安全红线（刷机前必读）

1. **串口只接三根线**：使用 `3.3V` USB-TTL，仅接 `TX` / `RX` / `GND`；**严禁接 `VCC`，严禁 5V 电平**。串口参数 `115200 8N1`，硬件与软件流控全部关闭。
2. **严禁擦写只读校准区**：`u-boot`、`others`、`parameter tags`、`wlan`、`wlan_ext`（前 13 MiB）及 `bbt_reserved` 均存放启动代码或每机唯一的光模块/无线校准参数，擦除即不可恢复。
3. **首次上机先做 TTL 纯内存试跑**：`.uimg` 仅加载到内存运行，0 字节写入 Flash，断电即恢复原厂；确认 Flash、网口、WebUI 全部正常后再落盘。
4. **安装器只能在路由器 Linux 用户态运行**，不能在 U-Boot 命令行下执行；落盘期间严禁断电；重启前必须把安装器生成的 3 MiB 全分区备份拉回电脑。
5. **两条引导路线二选一**（详见 [5.1](#51-两条引导路线二选一)）：`zwrt-uboot` 链式引导与 `Syzygy U-Boot` 不可混用安装工具与安装步骤。
6. **任何 `FAIL-CLOSED` 或门禁校验失败立即停止**，不要用 `--force-bootzpon` 等强制参数绕过。

---

## 三、固件构建

### 3.1 固件分区布局（`prod-single-104`）

当前 `fxfall/ZWRT` 与 `zwrt-uboot` 对 G7615 使用同一套物理布局（依据 `zx279132-zte-g7615.dts`）：

| 分区 | 偏移 / 大小 | 属性 | 说明 |
| :--- | :--- | :--- | :--- |
| `u-boot` | `0x00000000` / 3 MiB | RO | 引导程序（`3m` 布局：Slot A `0x1c0000`、Slot B `0x220000`、Env `0x280000`） |
| `others` | `0x00300000` / 2 MiB | RO | 原厂只读数据 |
| `parameter tags` | `0x00500000` / 2 MiB | RO | CU（`vid=57`）/ CMCC 的 `paramtag` 与 BOSA 光校准 |
| `wlan` | `0x00700000` / 2 MiB | RO | CT（`vid=91,141`）的 `paramtag` 与光校准；CU/CMCC 的 MT7916 无线校准 |
| `wlan_ext` | `0x00900000` / 4 MiB | RO | CT 的 MT7916 无线校准 |
| `kernel` | `0x00d00000` / 12 MiB | 可写 | 64-bit FIT 内核（`conf@132SG`） |
| `bootmeta` | `0x01900000` / 1 MiB | RO | 启动状态块（`zwrt-uboot` 不使用） |
| `rootfs` | `0x01a00000` / 104 MiB | 可写 | 单卷 `ubi0:rootfs`（SquashFS） |
| `rootfs_data` | `0x08200000` / 125 MiB | 可写 | 独立 `ubi1:rootfs_data`（UBIFS 覆盖层） |
| `bbt_reserved` | `0x0ff00000` / 1 MiB | RO | SPI-NAND 坏块表保留区 |

> 上游 `docs/flashing/ttl-flash-g7615.md` 第四节仍残留旧的 Scheme A 分区描述（`kernel` 8 MiB @ `0x07700000` + `ubi` 128 MiB @ `0x07f00000`），与本表不一致，**不可照搬其擦写命令**。实际分区一律以设备内 `cat /proc/mtd` 为准。

### 3.2 硬件规格

| 项目 | 规格 |
| :--- | :--- |
| SoC | ZX279132（四核 Cortex-A53，250–1100 MHz） |
| 内存 / 闪存 | 512 MiB DDR（含 32 MiB WOE 预留）/ 256 MiB SPI-NAND |
| 网络 | 多制式自适应 10G PON + 1× 2.5G（`RTL8221B`）+ 3× 1G + 双 USB 3.0 |
| 无线 | MT7976CN / MT7916AN Wi-Fi 6（0-CPU WOE 已启用） |
| 运营商版本 | 联通 CU `vid=57` / 电信 CT `vid=91,141` / 移动 CMCC（实测机 `vid=117`） |

### 3.3 构建输入：`configs/zte_g7615.config`

配置按功能分组，可按需增删注释项：

| 分组 | 内容 |
| :--- | :--- |
| 目标平台 | `CONFIG_TARGET_zte=y`、`CONFIG_TARGET_zte_zx279132=y`、`..._DEVICE_zte_g7615=y`（上游已拆分独立 `zx279132` 子目标） |
| 编译缓存 | `CONFIG_DEVEL=y` + `CONFIG_CCACHE=y`（`CCACHE` 依赖 `DEVEL`，缺一会被 `make defconfig` 静默清除） |
| 内置插件 | `luci-app-zte-sqm`、`luci-app-zte-iptv`、`luci-theme-glass`、`luci-app-zmesh`、`luci-mod-rpc`、中文 LuCI |
| 透明代理依赖 | `kmod-nft-tproxy`、`kmod-nft-socket`、`kmod-nft-queue` |
| 第三方代理面板 | `luci-app-sing` + 自定义预编译 `sing-box` 核心（由工作流注入） |
| 应用商店 | `luci-app-store`（iStore feed）、`luci-compat`、`tar`（关闭 `TAR_BZIP2/XZ/ZSTD` 避免 xz 可见性问题） |
| 显式关闭 | WireGuard 相关包、LuCI 默认主题 `design` |

设备默认包（`luci-app-zte-sqm`、`kmod-mt7915e`、`kmod-mt7916-firmware`、`wpad-openssl`、`zte-wlan-caldata`、`npu-qos`、`ubi-utils`/`nand-utils` 等）由 `target/linux/zte/image/pon-onus.mk` 自动拉入，无需重复声明；`initramfs.itb` 由 `ZTE_SEPARATE_INITRAMFS` 默认生成，无需手动开启 `CONFIG_TARGET_ROOTFS_INITRAMFS`。

### 3.4 CI 实际执行内容

工作流在克隆源码后还会执行以下注入与补丁（本地构建时不会自动生效）：

1. **注入自定义包**
   - `luci-app-sing`：从 `77160860/luci-app-sing` 克隆至 `package/custom/`；
   - 自定义 `sing-box` 核心：从 `77160860/OpenWRT@main` 取 Makefile / conf / init（预编译 `sing-box-arm64`，替换 packages feed 中 1.12.25 源码编译版），并移除 `package/feeds/packages/sing-box` 软链避免重复定义；每次构建先删除 `dl/sing-box-*` 旧缓存以拉取最新核心；
   - `luci-theme-glass`：从 `77160860/luci-theme-glass` 克隆至 `package/custom/`；
   - `luci-app-autosign`：从 `shamisen-dev/luci-app-autosign` 克隆至 `package/custom/`（定时自动签到，仅依赖 `curl`）；
   - iStore：向 `feeds.conf.default` 追加 `linkease/istore@main` feed。
2. **Kconfig 调整**
   - 移除 `target/linux/zte/image/Config.in` 中对 WireGuard 包的 `select`；
   - 将 `luci-app-store`、`tar` 两个 `MENU:=1` 符号的 Kconfig 块提升至顶层并解除依赖限制，确保被 `make defconfig` 选中。
3. **界面与统计定制**
   - LuCI 概览移除主机名、目标平台、存储区块；
   - CPU 占用拆分 `USR` / `SYS`，NPU 会话拆分 `TCP` / `UDP`（含内核 flowtable 统计补丁与 `rpcd-mod-luci` 上报补丁）。
4. **版本号**：固件描述改写为 `ZWRT r<年份>-<源码短 SHA>`，并同步 `openwrt_release` 与 `os-release`。
5. **校验**：编译前检查上述注入与补丁均已生效，缺失即失败退出。

### 3.5 构建产物

固件产物位于 `bin/targets/zte/zx279132/`，Release 中文件名为：

| 文件名 | 用途 |
| :--- | :--- |
| `zwrt-zte-zx279132-zte_g7615-initramfs.itb` | 内存引导包（64-bit FIT `conf@132SG`），用于 TTL TFTP 试跑与救砖 |
| `zwrt-zte-zx279132-zte_g7615-squashfs-sysupgrade.bin` | 正式持久化固件（`prod-single-104` 布局） |
| `zwrt-zte-zx279132-rootfs.cpio.gz` | 根文件系统原始包 |
| `zwrt-zte-zx279132-zte_g7615.manifest`、`sha256sums` | 软件包清单与校验和 |

勾选 `all_kmods` 时会额外生成 `zwrt-kmods-packages.tar.zst`（全量 kmod 包，供自建软件源）；校验固件完整性使用 `sha256sums`。

### 3.6 手动触发构建

在 Actions 页面选择 **Build ZWRT Firmware (ZTE G7615)** → `Run workflow`：

| 输入项 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `config_file` | `configs/zte_g7615.config` | 使用的编译配置路径 |
| `enable_ccache` | `true` | 启用 `.ccache` + `dl` 双缓存（首次 45–90 分钟，命中缓存约 15–25 分钟） |
| `all_kmods` | `false` | 同时打包全部 kmod 模块 |

### 3.7 本地 Linux / WSL 构建（可选）

本地构建不会自动应用 3.4 节的注入与补丁；若需与 CI 产物一致，请按工作流中的步骤手动执行。基础流程：

```bash
sudo apt update -y && sudo apt install -y ack antlr3 asciidoc autoconf automake autopoint \
  binutils bison build-essential bzip2 ccache clang cmake cpio curl device-tree-compiler \
  fastjar flex gawk gettext git gperf haveged help2man intltool libelf-dev libglib2.0-dev \
  libgmp3-dev libltdl-dev libmpc-dev libmpfr-dev libncurses-dev libpython3-dev libssl-dev \
  libtool libyaml-dev libz-dev lld llvm mkisofs ninja-build p7zip p7zip-full patch pkgconf \
  python3 python3-pip python3-ply python3-docutils python3-pyelftools qemu-utils re2c \
  rsync scons squashfs-tools subversion swig texinfo uglifyjs upx-ucl unzip vim wget xmlto \
  xsltproc xxd zlib1g-dev zstd

git clone -b master https://github.com/fxfall/ZWRT.git
cd ZWRT
cp /path/to/zte_g7615.config .config
./scripts/feeds update -a && ./scripts/feeds install -a
make defconfig
make download -j$(nproc)
make -j$(nproc) || make -j1 V=s
```

更多说明见上游 [`docs/build-and-packages/build-guide.md`](https://github.com/fxfall/ZWRT/blob/master/docs/build-and-packages/build-guide.md)。

---

## 四、zwrt-uboot 构建

工作流 **Build ZWRT U-Boot (ZTE G7615)** 克隆 `fxfall/zwrt-uboot@main`（可指定分支或 commit），编译并发布：

| 产物 | 说明 |
| :--- | :--- |
| `u-boot-zwrt-g7615.uimg` | 正式版二段引导程序（入口 `0x81000000`，不超过 256 KiB 槽位上限） |
| `u-boot-zwrt-g7615_probe.uimg` | 只读探针版，编译期锁定全部 Flash 写入，用于首次 TTL 内存试跑 |
| `zwrt-uboot-install-g7615` | 静态 ARM64 单文件安装器，内嵌正式版 `.uimg`，零外部依赖 |

工作流同时执行：

- 幂等应用 `uboot-test-denali-fix.patch`（修复上游宿主机测试对 `DENALI_NAND` 的过时断言，上游修复后自动跳过）；
- 宿主机回归测试（正式版与探针版均跑 `test_zwrt_uboot_host.py`）；
- 产物校验（`.uimg ≤ 262144 B`、安装器为 ARM64 ELF）。

手动触发可选输入：`build_probe`（默认 `true`）、`uboot_ref`（默认 `main`）。

---

## 五、刷机流程

### 5.1 两条引导路线（二选一）

| 维度 | 路线 A：`zwrt-uboot` 链式引导（本仓库，已实机验证） | 路线 B：Syzygy U-Boot |
| :--- | :--- | :--- |
| 引导分区 | 原厂 Stage-1 / Stage-2 零改动，利用 `u-boot` 分区尾部空闲空间放双槽 | 替换为 Syzygy `M6.x-OPEN` U-Boot |
| 安装方式 | `zwrt-uboot-install-g7615 --flash` | Syzygy 官方安装流程（不在本仓库范围） |
| 可写固件布局 | `prod-single-104` | `prod-single-104` |
| 恢复界面 | 5 秒 LOS 闪烁窗口 + HTTP / DHCP / DNS / Telnet | Syzygy Web 恢复 |
| 固件写入 | WebUI 上传 `sysupgrade.bin`，或内存版内 `sysupgrade` | 同左，或 Syzygy 自带升级流程 |

两条路线最终写入的都是同一套 `prod-single-104` 固件；差异仅在引导层。**不要**在已安装 `zwrt-uboot` 的设备上再运行 Syzygy 安装步骤，反之亦然。本文档后续步骤全部按路线 A 编写。

### 5.2 真机实测环境

| 项目 | 实测值 |
| :--- | :--- |
| 机型 / SoC | `vid=117-G7615` / `ZX279132@A53,1100MHZ` |
| 原厂 Stage-1 / Stage-2 | `U-Boot 2016.01-rc3 (Nov 15 2023)`，`versioninfo=U-Boot V2.0.5P1N11`，含 `bootzpon` |
| NAND | Micron `MT29F2G01ABAGDWB`，256 MiB（128 KiB 擦除块 / 2048 B 页 / 64 B OOB） |
| DDR | 原厂显示 496 MiB；`zwrt-uboot` 下显示 480 MiB（16 MiB 为保留内存） |
| 原厂 Env | `mtdpart=0x1, offset=0x280000, size=0x20000` |
| 串口 | `115200 8N1`，`console=ttyAMA0,115200n8` |

所需文件均来自最新的 `uboot-g7615-*` Release：

| 文件名 | 说明 |
| :--- | :--- |
| `u-boot-zwrt-g7615_probe.uimg` | 只读探针版，首次试跑必用 |
| `u-boot-zwrt-g7615.uimg` | 正式版 |
| `zwrt-uboot-install-g7615` | 单文件安装器（内嵌正式版 `.uimg`） |

下载方式（自动取最新 `uboot-g7615-*` 标签）：

```sh
TAG=$(curl -fsSL "https://api.github.com/repos/77160860/G7615V1/releases?per_page=30" \
  | grep -o '"tag_name": *"uboot-g7615-[^"]*"' | head -1 | cut -d'"' -f4)
BASE="https://github.com/77160860/G7615V1/releases/download/$TAG"
curl -fsSLO "$BASE/u-boot-zwrt-g7615_probe.uimg"
curl -fsSLO "$BASE/u-boot-zwrt-g7615.uimg"
curl -fsSLO "$BASE/zwrt-uboot-install-g7615"
```

> 三个文件必须来自**同一个 Release 标签**，不得混用；文件大小每次构建略有浮动，以 Release 附件为准。

### 5.3 准备与连接

1. 电脑网线接路由器 LAN 口（任意网口均可用），有线网卡设静态 IP `192.168.1.100/24`。
2. 启动 TFTP 服务端（如 Tftpd64），**放行 UDP 69**，把 `.uimg` 放入 TFTP 根目录。
3. 先打开串口终端，再彻底断电 5 秒后冷启动，连续敲回车/空格打断 `bootdelay`，进入原厂 U-Boot 提示符。

### 5.4 留底原厂环境并验证网络

```text
printenv
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.100
ping 192.168.1.100
```

- **对 `printenv` 全文截图留底**，重点保存 `bootcmd`、`mtdparts`、`ethact`、`ethaddr`。
- `ping` 返回 `host 192.168.1.100 is alive` 即网络可用；开机日志中的 `Net: No ethernet found.` 只是早期初始化打印。
- 原厂 U-Boot 没有 `tftpboot` 命令，请使用 `tftp`（参数语法相同）。

### 5.5 步骤一：TTL 纯内存试跑（0 字节写入 Flash）

**1）探针版（必做）**

```text
tftp 0x89200000 u-boot-zwrt-g7615_probe.uimg
bootm start 0x89200000
bootm loados
dcache flush
icache flush
go 81000000 httpd
```

关键约束：

- **必须执行 `bootm loados`**：将载荷从 `0x89200000+0x40` 搬移到入口 `0x81000000`；漏掉会触发 `enter do_sync exception...`（断电即恢复，不是硬件故障）。
- **TFTP 地址必须是 `0x89200000`**，严禁下载到 `0x81000000`（入口自覆盖）。
- 校验串口输出 `Bytes transferred`、`Data Size` 与 `Verifying Checksum ... OK`。
- 本机 V2.0.x 收尾用 `go 81000000 httpd`；无响应时可试 `bootm go httpd`。
- 全程**不执行 `saveenv`**，不修改 `bootcmd` / `mtdparts`。

验收标准：串口出现 `U-Boot 2026.10-...`、`g7615 ZX279132 [PROBE-RO]`、Flash 识别容量正确、`G7615-PROBE>` 提示符；电脑访问 `http://192.168.1.1` 或 `http://failsafe.lan/` 能打开恢复界面。

**2）正式版（仍为 0 写入）**

断电重启回到原厂提示符，仅将第一行替换为：

```text
tftp 0x89200000 u-boot-zwrt-g7615.uimg
bootm start 0x89200000
bootm loados
dcache flush
icache flush
go 81000000 httpd
```

横幅应变为 `g7615 ZX279132`（不带 `[PROBE-RO]`），WebUI 同样可访问。

### 5.6 步骤二：安装器只读体检与落盘

**1）上传安装器**

```sh
scp zwrt-uboot-install-g7615 root@192.168.1.1:/tmp/
```

若原厂系统未开 SSH，可 Telnet 登录后由路由器主动从电脑 TFTP 拉取（电脑 IP 需与路由器互通）：

```sh
cd /tmp && tftp -g -r zwrt-uboot-install-g7615 192.168.0.100
chmod +x /tmp/zwrt-uboot-install-g7615
```

若报 `tftp: sendto: Permission denied`，多为源/目的 IP 或防火墙问题，换一个可达的 TFTP 服务器地址即可。

**2）核对分区**

```sh
cat /proc/mtd
```

确认存在 3 MiB 的 `u-boot` 分区（擦除块 128 KiB），且 `parameter tags`、`wlan`、`wlan_ext` 等只读校准区完好。

**3）只读体检（0 写入）**

```sh
/tmp/zwrt-uboot-install-g7615 --check --force-board
```

原厂内核 `/proc/device-tree/compatible` 仅上报 SoC 级 `zte,132s`，与安装器板级目标 `zte,g7615` 不同，因此**每次调用都必须带 `--force-board`**（仅跳过这一项；其余 6 重门禁照常执行）。预期看到 `[CHECK PASS] Audit succeeded cleanly`；除首行 `WARNING` 外，出现任何 `FAIL-CLOSED` 或 `hook proof failed` 均须立即停止。

**4）正式写入（建议不带 `--reboot`，便于先拉回备份）**

```sh
/tmp/zwrt-uboot-install-g7615 --flash --force-board
```

流程分四段：全分区备份 → 按 `Slot B → Slot A → Env → S2 Str → S2 Ptr` 断电安全顺序写入并逐块读回比对 → 全分区逐字节校验 → 完成。写入期间严禁断电。

**5）拉回备份并重启**

```sh
scp 'root@192.168.1.1:/tmp/zwrt-boot-backup-*.bin' ./
```

确认本地备份为 **3,145,728 字节（3 MiB）** 后：

```sh
sync && reboot
```

### 5.7 步骤三：首次写入 ZWRT 固件

安装 `zwrt-uboot` 后，原厂系统已不再是默认启动目标，需要把本仓库构建的固件写入 `prod-single-104` 分区。

**方式 A（推荐）：通过 `zwrt-uboot` WebUI 刷入**

1. 重启后在 5 秒 LOS 红灯慢闪窗口内轻按机身任意恢复键（看到 80 ms 急闪即松手），或 TTL 串口按回车/空格，或向 UDP `:37541` 发拦截包，进入 WebUI。
2. 浏览器打开 `http://192.168.1.1`（或 `http://failsafe.lan/`）。
3. 在「固件与引导」页面上传 `zwrt-zte-zx279132-zte_g7615-squashfs-sysupgrade.bin`，确认类型识别为 `sysupgrade` 后执行刷入。
4. 刷写完成后重启，系统自动进入 ZWRT。

**方式 B（先内存试跑固件）**

在 WebUI 上传 `zwrt-zte-zx279132-zte_g7615-initramfs.itb`，选择「0 写入内存直启」；进入内存系统确认光口、Wi-Fi、NPU 正常后，再在系统内执行 `sysupgrade -n <sysupgrade.bin>` 落盘。

首次进入 ZWRT 默认信息：管理地址 `http://192.168.1.1`，用户名 `root`，密码为空；默认 Wi-Fi `ZWRT-2G` / `ZWRT-5G`。请第一时间设置管理密码与无线加密。

### 5.8 刷后验收

1. **冷启链路**：原厂 Stage-1 → `zwrt-uboot` → ZWRT Linux 正常启动。
2. **恢复模式**：上述任一方式可再次进入 WebUI；内置 HTTP + DHCP + DNS + Telnet。
3. **双槽自更新**：在二段 CLI 执行 `zwrtip <恢复IP>`，或在 WebUI 执行双槽自更新，确认落盘正常。
4. 在系统内查看 `cat /proc/mtd`，确认分区布局与 3.1 节一致。

---

## 六、升级与日常维护

| 场景 | 做法 |
| :--- | :--- |
| 已运行 ZWRT，升级固件 | LuCI 上传 `sysupgrade.bin` 或命令行 `sysupgrade`；也可回到 `zwrt-uboot` WebUI 上传镜像并刷写 |
| 已运行 ZWRT，更新 `zwrt-uboot` | 使用新 Release 的安装器重新执行 `--flash --force-board`（幂等，跳过未变化块），或在 WebUI 双槽更新 |
| 仍在原厂系统，更新 `zwrt-uboot` | 原厂 U-Boot 下 `run ub_orig_bootcmd` 进入原厂 Linux，再运行新安装器 |
| 重新构建固件 | 修改 `configs/zte_g7615.config` 后手动触发工作流；每日 Auto-Clean 也会自动触发一次全新构建 |
| 手动触发 U-Boot 构建 | 工作流输入 `uboot_ref` 可固定到指定 commit；`build_probe` 可关闭探针版 |

---

## 七、回退与救砖

安装器将原厂 `bootcmd` 备份到原厂 Env 变量 `ub_orig_bootcmd`，且原厂 Stage-1/Stage-2 一字节未改，可无损还原。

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

**方法 B：原厂串口永久还原 Env（二段与系统均无法进入时）**

```text
setenv bootcmd "${ub_orig_bootcmd}"
printenv bootcmd
saveenv
reset
```

务必保留双引号，防止含分号的命令被截断执行；核对 `printenv bootcmd` 与原厂一致后再 `saveenv`。

**方法 C：TFTP 还原原厂 Env 扇区（兜底）**

3m 布局下将备份中的 Env 区间 `0x280000`、长度 `0x20000` 擦写还原（内存侧对应 `0x89480000` 起，具体地址按 TFTP 载入基址换算）。

**固件损坏的救砖**：原厂 U-Boot 下按 5.5 节以 TTL TFTP 方式直接加载 `initramfs.itb`，进入内存系统后重刷 `sysupgrade.bin`；或进入 `zwrt-uboot` WebUI 重新上传完整固件。

---

## 八、常见问题

| 现象 | 原因与处理 |
| :--- | :--- |
| TTL 完全无输出 | 依次检查：TX/RX 短接回显 → 关闭流控 → 先开串口再冷启动 → 保持 GND 对调 TX/RX → 万用表测焊盘定位 TX（约 1.8 V 抖动） |
| `Unknown command 'tftpboot'` | 原厂 U-Boot 2016.01 无该命令，改用 `tftp` |
| `enter do_sync exception...` | 漏执行 `bootm loados`，载荷未搬移到 `0x81000000`；断电重来并补齐 |
| `tftp: sendto: Permission denied` | 路由器到 TFTP 服务器的 IP/防火墙不通；换可达地址（如 `192.168.0.100`） |
| `DT compatible 'zte,132s' != 'zte,g7615'` | 原厂 DT 仅含 SoC 级 compatible；加 `--force-board`，并核对其余门禁 |
| 开机 `Net: No ethernet found.` | 早期初始化打印，`ping` 可通即可正常 TFTP |
| `DRAM: 480 MiB` | 比原厂 496 MiB 少 16 MiB，为 `zwrt-uboot` / PSCI 保留内存，属正常 |
| 固件升级被拒绝并提示 `stock ZTE U-Boot 2016.01 is active` | 说明当前设备尚未安装 `zwrt-uboot` 或 Syzygy U-Boot；先按第五节完成引导层安装 |
| Auto-Clean 后找不到旧固件 | Release 每日清空，请重新下载最新构建或提前留存本地副本 |
| 每次构建都重新下载 `sing-box-arm64` | 正常现象：工作流每次构建都会清理 `dl/sing-box-*` 以拉取上游最新预编译核心 |

---

## 九、附录

### 安装器参数速查

| 参数 | 说明 |
| :--- | :--- |
| `--check` | 默认只读体检，0 写入 |
| `--flash [--ip 192.168.x.1] [--reboot]` | 备份 + 断电安全写序 + 逐字节校验 |
| `--uninstall` | 擦除双槽并还原原厂 `bootcmd` / `bootzpon` |
| `--rollback <backup.bin>` | 从 3 MiB 备份恢复 Slot A/B 与 Env |
| `--export-uimg <out>` | 从安装器抽出内嵌 `.uimg` |
| `--mtd /dev/mtdX` | 自动探测失败时手动指定引导分区 |
| `--force-board` | 仅跳过 DT compatible 检查，原厂内核 / 原厂 DT 必需 |

### 参考文档

- [fxfall/ZWRT 仓库](https://github.com/fxfall/ZWRT) · [Issue #269 自动编译教程](https://github.com/fxfall/ZWRT/issues/269) · [`docs/build-and-packages/build-guide.md`](https://github.com/fxfall/ZWRT/blob/master/docs/build-and-packages/build-guide.md) · [`docs/flashing/ttl-flash-g7615.md`](https://github.com/fxfall/ZWRT/blob/master/docs/flashing/ttl-flash-g7615.md)（注意其中的旧分区描述）
- [fxfall/zwrt-uboot](https://github.com/fxfall/zwrt-uboot)：链式引导器原理、WebUI 与完整安装器说明
- [77160860/luci-app-sing](https://github.com/77160860/luci-app-sing) · [sing-box 预编译核心](https://github.com/77160860/OpenWRT/tree/main/sing-box) · [luci-theme-glass](https://github.com/77160860/luci-theme-glass) · [luci-app-autosign](https://github.com/shamisen-dev/luci-app-autosign) · [linkease/istore](https://github.com/linkease/istore)

