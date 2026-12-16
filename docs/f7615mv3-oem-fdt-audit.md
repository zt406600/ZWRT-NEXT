# ZTE ZXHN F7615MV3 (vid=29) — 原厂 FDT 对照校验与 DTS 修正记录

本文记录 `target/linux/zte/files/arch/arm64/boot/dts/zte/zx279133-zte-f7615mv3.dts`
按原厂 FDT（运行中设备导出的 `/sys/firmware/fdt`）与 OEM 运行时证据逐项校验的结论、
已修正项，以及有意保留的差异。

设备：中国移动 ZXHN F7615MV3，HW V3.0，**vid=29**，ZX279133，512 MiB DDR，
256 MiB SPI-NAND（skyhigh HYF2GQ4UTACAE），OEM 软件 V2.3.0P1T11，
U-Boot `V2.0.0P1N19 20231229110636 0x1700000 0x00 0x83 0x83 0x540000`。

## 1. 证据来源

- **原厂 FDT（主证据）**：在 OEM 系统内通过 telnet root 导出
  `/sys/firmware/fdt`（40960 B，md5 `d2b33aa0c67ec937bc94eb5b61eb6d94`），
  再用 `dtc -I dtb -O dts` 反编译。
  - 与 GitHub Issue #232 压缩包内 `oem_fdt.dtb`（md5 `85ebe346…`）对比，只差
    两个节点（`isi0@14f00000`、`isi1@14f00000`）和 `chosen/versioninfo` 日期，
    其余硬件描述一致。
- **OEM 运行态**：
  - `/sys/kernel/debug/pinctrl/10e20000.pinctrl-zx-pinctrl/{gpio-ranges,pinmux-pins}`
  - `/sys/kernel/debug/gpio`（gpiochip0..4 基址 0/16/32/48/64）
  - `/proc/kallsyms` + `/dev/mem`：读取原厂内核 `current_board` 及 GPIO 命令表
  - GPIO 控制器寄存器（DIR `+0x00`、DATA `+0x14`，bank base `0x10d10000 + 0x40*n`）
  - `dmesg` 内存预留布局（idm/sehash/seddr/bmu/wifi）
- **OEM 固件文件**：由 `mtd12_rootfs1.bin`（JFFS2，用 `jefferson` 解包）取出的
  `kmodule/bspdriver.ko`、`rlt8226b.ko` 等，配合 AArch64 反汇编核对驱动行为。
- **实机备份**：`../f7615mv30-mtd-backup-20261216/`（名称沿用旧目录名，内容为
  本机 F7615MV3 的 14 个 MTD 分区与元数据，见其中的 `mtd_layout.txt`、
  `oem_gpio_table_f7615mv3.txt`）。

## 2. 已修正的 DTS 项

### 2.1 PCIe1 链路速度（原 DTS 错误）

原厂 FDT：

```dts
pcie@15200000 { target-speed = <0x02>; }   /* pcie0: Gen2 = 5 GT/s */
pcie@15202000 { target-speed = <0x01>; }   /* pcie1: Gen1 = 2.5 GT/s */
```

实机 OEM `/sys/bus/pci/devices/`：

| 设备 | 端点 | current_link_speed |
|---|---|---|
| 0000:00:00.0 → 0000:01:00.0 | 14c3:790a (MT7916 HIF) | 5 GT/s |
| 0001:00:00.0 → 0001:01:00.0 | 14c3:7906 (MT7916 HIF) | 2.5 GT/s |

公共 `zx279133.dtsi` 给两个控制器都写死了 `max-link-speed = <2>`，
而 `242-pci-zx279133-pcie.patch` 的驱动逻辑是：

```c
if (pci->max_link_speed < 1 &&
    !of_property_read_u32(pci->dev->of_node, "target-speed", &target_speed) &&
    target_speed >= 1 && target_speed <= 3)
        pci->max_link_speed = target_speed;
```

即 `max-link-speed` 存在时 `target-speed` 被忽略，pcie1 会被错误地设成 Gen2。

已在 `zx279133-zte-f7615mv3.dts` 修正为：

```dts
&pcie0 {
	/delete-property/ max-link-speed;
	target-speed = <2>;
	status = "okay";
};

&pcie1 {
	/delete-property/ max-link-speed;
	target-speed = <1>;
	status = "okay";
};
```

（驱动在 `max-link-speed` 缺失时回退读取 `target-speed`，分别得到 2 / 1。）

### 2.2 前面板 LED 与按键节点

原厂 FDT 只有空壳节点：

```dts
leds     { compatible = "zxic,zx-leds"; };
keys     { compatible = "zxic,gpio-keys"; };
key_maps { compatible = "zxic,gpio-key-evdev"; };
```

具体引脚在原厂内核的 GPIO 命令表里（运行期从 `/dev/mem` 读出；
`current_board` @ `0xffffffc010b83930`，命令表 @ `0xffffffc010b9a6b8`，
179 项 × 24 B，字段 0 为 Linux 全局 GPIO 号，+0x10 为 OEM 名称字符串）：

| 面板丝印 | OEM 名称 | 全局 GPIO | Linux 引用 | 引脚 |
|---|---|---|---|---|
| 电源 | LED_POWER | 1 | `<&gpio0 1>` | p0-0 |
| 注册 | LED_PON | 23 | `<&gpio1 7>` | p1-8 |
| 光信号 | LED_LOS | 5 | `<&gpio0 5>` | p0-4 |
| 电话 | LED_PHONE1 | 4 | `<&gpio0 4>` | p0-3 |
| 1 | LED_2.5GPHY | 66 | `<&gpio4 2>` | p4-6（OEM lan_led0） |
| 2 | LED_LAN2 | 67 | `<&gpio4 3>` | p4-7（OEM lan_led1） |
| 3 | LED_LAN3 | 68 | `<&gpio4 4>` | p4-8（OEM lan_led2） |
| 4 | LED_LAN4 | 69 | `<&gpio4 5>` | p4-9（OEM lan_led3） |
| 无线 | LED_WLAN | 2 | `<&gpio0 2>` | p0-1 |
| WPS | LED_WPS_G | 29 | `<&gpio1 13>` | p2-0 |
| USB-1 | LED_USB | 6 | `<&gpio0 6>` | p0-5 |
| USB-2 | LED_USB2 | 13 | `<&gpio0 13>` | p0-12 |

按键：

| OEM 名称 | 全局 GPIO | Linux 引用 | 引脚 | 极性 |
|---|---|---|---|---|
| KEY_RESTORE (reset) | 0 | `<&gpio0 0>` | p0-14 | 空闲高 / 低有效 |
| WLAN_SW (wps) | 30 | `<&gpio1 14>` | p2-1 | 空闲高 / 低有效 |

校验依据：

- 上述全局 GPIO 号与 OEM `gpio-ranges`（见下）换算的 pad 一致：
  LED 4 个口对应 OEM pinctrl 的 `lan_led0..3_pins` = p4-6..p4-9。
- 极性：LED 输出实测与照片一致（拍照时 电源/无线/4 亮，其余灭；
  电源默认 `w2=0` 亮，其余默认 `w2=1` 灭）；按键输入寄存器实测空闲高：
  `bank0 DATA=0x21F1`（bit0=1）、`bank1 DATA=0x6483`（bit14=1）。
- 面板丝印由硬件照片确认：`电源 注册 光信号 电话 1 2 3 4 无线 WPS USB-1 USB-2`。

DTS 中已按上表补齐 `leds`（含 `led-phone`、`led-power` aliases）和 `keys`
（`KEY_RESTART` / `KEY_WPS_BUTTON`，`debounce-interval = <60>`）。

### 2.3 2.5G PHY 复位脚：gpio0.8 → gpio1.0

原 DTS 沿用 UV3b/E1 推断值 `<&gpio0 8 GPIO_ACTIVE_LOW>`，**不对**。

- OEM 命令表中索引 49（`0x31`）名称为 `PHY_RST`，gpio = 16 = `gpio1.0`；
- `rlt8226b.ko` 初始化调用 `bsp_xgphy_reset()` → `bspdriver.ko` 的
  `do_cmd_set(0x31, …)` → 查 `current_board` 命令表 index 0x31 → gpio16；
  序列为 `reset(1) → 延时 → reset(0)`，低电平复位、空闲高，
  与 `GPIO_ACTIVE_LOW` 及驱动 `gpiod` 流程（GPIO_OUT_HIGH 拉低复位再释放）一致；
- 实机寄存器佐证：`bank1 DIR=0x2487`（bit0=1 输出）、
  `bank1 DATA=0x6483`（bit0=1，复位已释放）；
- `gpio0.8` 在 OEM 表中是 `WIFI_1V` 电源使能（`bank0 DATA=0x21F1` bit8=1），
  不是 PHY 复位；此前把它当 PHY reset 会误控 Wi-Fi 1V 电源。

现 DTS 已改为 `reset-gpios = <&gpio1 0 GPIO_ACTIVE_LOW>`，并在头部排除清单/
`&mdio0` 注释中记录；同型号 G7615AV5 的资料也记录
`RTL8226B @ MDIO0 PHY1, PHY_RST = GPIO16 / gpio1.0, active-low`。

## 3. 与原厂 FDT 一致、无需修改的部分

| 子系统 | 核对结论 |
|---|---|
| `memory@80000000` | `0x80000000..0x9fffffff`（512 MiB）一致；OEM 由 cmdline `mem=512M` + `patch=9ff70000`，ZWRT DTS 的 `secmon@9ff70000` 0x90000 一致 |
| GIC / timer / PSCI / UART0 / chosen | 基址、SPI 号、stdout-path 全部一致 |
| 5× GPIO 控制器 | 基址/中断一致；`gpio-ranges` 全部一致：<br>`gpio0: 0↔14, 1..14↔0..13, 15↔15`<br>`gpio1: 0..8↔16..24, 9..12↔66..69, 13..15↔25..27`<br>`gpio2: 0..15↔28..43`；`gpio3: 0..15↔44..59`；`gpio4: 0..5↔60..65` |
| MDIO0 / 内部 GE PHY | `uni-phy` 列表含 `0xb/0xc/0xd` → 与 DTS `phy11/12/13`（lan2..lan4）一致；2.5G 外部 PHY `@1` 与 OEM `rlt8226b.ko` 一致 |
| MDIO1 | 原厂 FDT 上 status okay，但其 pinctrl 引脚 p2-0/p2-1 同时是 WPS LED/按键所在 pad，OEM 也未申请 pinctrl；ZWRT 保持 disabled 正确 |
| PCIe reg / ranges / dma-ranges | 两个控制器地址、窗口、`dma-ranges` 一致 |
| PCIe INTx interrupt-map / MSI | GIC SPI 105/113..110、156/164..161 及 `msi_num` 67..98 / 118..149 全部一致 |
| USB | 两个 xHCI 基址、SPI 63/65、双口均一致（原厂使用 generic-xhci，ZWRT 用自带 zte,zx279133-xhci 驱动） |
| SPIFC | 基址 `0x10d0f000`、SPI 33、pinctrl 引脚 p3-9..p4-1 一致；OEM part@256 分区表与 DTS 保留的前 23 MiB 分区一致（u-boot@0/3M、others@3M/2M、parameter tags@5M/2M、wlan@7M/2M、usercfg@9M/8M、middle@11M/6M，kernel1 起点 0x1700000） |
| PVT / efuse | efuse `14f11000`、ttrim 位置（OEM `param-efuse-ttrim-bits = <0x88a 5>` ↔ ZWRT nvmem `calibration@44`）一致；ZWRT pvt 驱动不使用 OEM 的中断属性 |
| WDT0 / WDT1 | 基址/SPI 与 OEM 一致（ZWRT 只启用 wdt0，wdt1 保留 disabled） |
| PWM / CPU regulator | `0x14f10000`、PWM 通道 1、`voltage-table` 11 档（0.800–0.881 V）与 OEM regulator 一致 |
| Crypto / WOE | IPsec `0x12000000`/`0x13000000`、11 个 SPI 174..184；WOE `0x19200000` 区间、SPI 172/173 一致 |
| CPU OPP | 500/688/900/1000/1100/1200/1300 MHz 与电压档一致；见 §4 说明 |

## 4. 与原厂 FDT 的有意差异（保留 ZWRT 方案）

- **MDIO1**：原厂 enabled，ZWRT disabled（引脚已被 LED/按键占用，无实际外设）。
- **光口 I2C**：原厂启用硬件 `i2c@14f04000`（p0-8/p0-9）；ZWRT 在相同两根 pad
  （gpio0.9/gpio0.10 = p0-8/p0-9）上用 `i2c-gpio`（`pon_i2c`）bit-bang，
  与 F7005TV3/F7615UV3b/F7615MV30 等 ZX279133 ONU 的 ZWRT 方案一致。
- **VoIP/音频**：原厂启用 `ssp@14f05000`、`tdm@14f07000`、`isi0/isi1`；
  ZWRT 未适配 POTS SLIC，DTS 中保持 disabled。
- **以太网/NPU/SerDes/MSI**：原厂 FDT 中 `nppt`/`xpcs`/`uni_serdes`/`msi` 为 disabled
  （OEM 用旧驱动）；ZWRT 使用重写的 `zte,zx279133-nppt`、`snps,dw-xpcs`、
  `zte,zx279133-uni-serdes`、`zte,zx279133-msi` 驱动，因此 enabled。
- **PCIe pinctrl 状态**：原厂 pcie 节点带 `pinctrl-names = "pcie0","pcie1"` +
  `pinctrl-0/1`；ZWRT pcie 驱动不解析 pinctrl 状态，未照搬（F7615MV30 同 dtsi
  无此属性已实机跑通 PCIe/Wi-Fi；若 MV3 首启 PCIe 异常，可再针对
  pcie0_pins(p4-2,p4-3)/pcie1_pins 单独处理，注意 pcie1 组在 ZWRT pinctrl 表中
  还包含 p4-6/p4-7，与 LED 引脚重叠，不能直接整组套用）。
- **SPI-NAND 频率**：OEM FDT 控制器 100 MHz / flash 104 MHz；ZWRT 保守使用 50 MHz。
- **CPU 1.4 GHz OPP**：OEM FDT 最高 1.3 GHz（`opp@1300000000`）；公共
  `zx279133.dtsi` 另含 1.4 GHz/881 mV 档（共享 dtsi 选择，待在 MV3 实机验证）。
- **MEM carveouts**：OEM 通过内核代码固定预留
  `0x98800000` 起 120 MiB（idm 0x98800000/24M、sehash 0x9a000000/16M、
  seddr 0x9b000000/2M、bmu 0x9b200000/28M、wifi 0x9ce00000/50M）；
  ZWRT 按其一贯驱动绑定（`memory-region`）在 DTS `reserved-memory` 里预留
  `ipsec@8f800000` 2M、`se_ddr@91000000` 32M、`woe@93000000` 32M、
  `secmon@9ff70000` 576K 及 bmu/se-hash/idm，驱动从 DT 读取地址，属 ZWRT 自选布局。

## 4.1 Stage-2 DTS 写权限调整（BootWeb 刷机准备）

- `kernel`、`ubi`：去掉 `read-only`；`ubi` 增加 `compatible = "linux,ubi"`，
  216 MiB 分区为裸 UBI（`rootfs`=SquashFS + `rootfs_data`=UBIFS），不是 JFFS2。
- `u-boot`：去掉 `read-only`，用于从 ZWRT/SSH 安装/更新 BootWeb（写入空闲块
  16..18 镜像、19 state、20..21 env@0x280000）；其代码块 0..15 仍由 BootWeb
  写白名单与安装器保护，原厂 `others/parameter tags/wlan/usercfg/middle`
  与尾部 `bbt_reserved` 1 MiB 保持只读。
- `zte_f7615mv3.mk`：移除 Stage-1 的 `IMAGES :=` / `ARTIFACTS :=`，恢复输出
  `squashfs-sysupgrade.bin`（USTAR tar：FIT kernel `config-1` + SquashFS root）
  与 `initramfs.itb`。
- 顺带修复 Linux 7.3.9 下 `package/kernel/r8152` 缺 `<linux/hex.h>` 的编译失败。

## 5. 待实机确认项（Stage-2 前）

1. `zte_f7615mv3` 目前仍是 Stage-1（`IMAGES :=` 空，仅 `initramfs.itb`）；
   首次实机启动需确认 SPI-NAND ID/OOB、`uni_serdes`/2.5G、PCIe Gen1/Gen2
   实际 link speed 与 Wi-Fi 绑定。
2. `io` 极性/灯位已按 OEM 表与照片核对；可视需要再逐个点灯验收
   （尤其 LAN LED 的硬件 `lan_led` 功能与 GPIO 模式的取舍）。
3. `led-phone`/POTS 尚未驱动（仅声明 LED，不驱动 SLIC）。
4. ZWRT `reserved-memory` 在 512 MiB 机器上的实际可用内存与 OEM 120 MiB
   预留相比，依赖 ZWRT 驱动自洽。

## 6. 复现方法

```bash
# 1) 从设备导出原厂 FDT（需本机开 TFTP WRQ 服务，或直接用其他方式取回）
#    设备 telnet root 执行：
#    tftp -p -l /sys/firmware/fdt -r live_fdt.dtb 192.168.1.160 <port>
dtc -I dtb -O dts -o /tmp/live_fdt.dts live_fdt.dtb

# 2) 解包原厂 JFFS2 rootfs 以查看 bspdriver.ko / rlt8226b.ko
jefferson -d /tmp/jffs_mv3 f7615mv30-mtd-backup-20261216/mtd12_rootfs1.bin
llvm-objdump -dr --no-show-raw-insn /tmp/jffs_mv3/kmodule/bspdriver.ko
llvm-objdump -dr --no-show-raw-insn /tmp/jffs_mv3/kmodule/rlt8226b.ko

# 3) 读取 OEM 运行态 GPIO 表（root、/dev/mem 可读时）
#    /proc/kallsyms: current_board @ 0xffffffc010b83930
#    phys = vaddr - (0xffffffc010080000 - 0x80080000)
#    命令表 @ 0xffffffc010b9a6b8（179 × 24B，首字段为全局 GPIO 号，
#    +0x10 为名称字符串；字符串区约在 0xffffffc0109d2200 起）
#    结果已整理在 ../f7615mv30-mtd-backup-20261216/oem_gpio_table_f7615mv3.txt

# 4) 编译校验 DTS（无交叉 gcc 时也可单独预处理 + dtc）
K=build_dir/target-aarch64_cortex-a53_musl/linux-zte_zx279133/linux-7.3.8
D=target/linux/zte/files/arch/arm64/boot/dts/zte
gcc -E -nostdinc -I$D -I$K/include -I$K/arch/arm64/boot/dts \
    -undef -x assembler-with-cpp \
    $D/zx279133-zte-f7615mv3.dts -o /tmp/mv3.dts.pp
dtc -I dts -O dtb -o /tmp/mv3.dtb /tmp/mv3.dts.pp
```
