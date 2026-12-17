# luci-app-flowproxy (ZWRT 定制版)

面向 **ZWRT (ZTE ZX279133 / ZX279132)** 平台的透明代理分流、DNS 转发、双栈 IPv6 治理、O(1) AdBlock 过滤与健康自愈 LuCI 插件。

本插件在开源社区优秀项目 [`0x5826/openwrt-packages-extras`](https://github.com/0x5826/openwrt-packages-extras) 中的 `luci-app-flowproxy` 基础上深度演进与定向适配，结合中兴平台 NPU 硬件流表加速能力（FPSM v4）与嵌入式低开销运行要求进行了大量针对性重构。

---

## 来源与致谢 (Origin & Acknowledgements)

### 上游来源

- **原始项目**：[`0x5826/openwrt-packages-extras`](https://github.com/0x5826/openwrt-packages-extras)（子目录：`luci-app-flowproxy`）
- **原作者**：[@0x5826](https://github.com/0x5826)

谨向原作者 **@0x5826** 致以诚挚感谢！上游 `luci-app-flowproxy` 奠定了本插件的核心理念与架构基石——包括基于现代 OpenWrt `fw4` (`nftables`) 的旁路由/透明分流设计、DNS 协同机制、守护进程健康探活与自动降级自愈（Watchdog）、`ucode` RPCD 后端以及现代客户端 JavaScript LuCI 交互界面。没有上游项目的开创性工作，就没有 ZWRT 定制版本的快速落地与演进。

### 开源生态致谢

本插件的构建、运行与优化同样离不开以下开源项目与社区维护者的贡献：

- **[OpenWrt](https://openwrt.org/) & [ImmortalWrt](https://immortalwrt.org/)**：固件构建体系、`procd` 服务管理、`uci` 配置框架、`rpcd` / `ucode` 运行时与 `uclient-fetch`。
- **[LuCI](https://github.com/openwrt/luci)**：OpenWrt 现代化 Web 管理框架与国际化（i18n）工具链。
- **[Netfilter / nftables](https://netfilter.org/)**：内核数据包过滤、集合匹配与 `nf_flow_table` 硬件/软件快速转发基础设施。
- **[iproute2](https://wiki.linuxfoundation.org/networking/iproute2)** (`ip-full`)、**[iputils](https://github.com/iputils/iputils)** (`arping`)、**[cURL](https://curl.se/)** 与 **jsonfilter**：底层路由、邻居探活与规则解析工具。
- **GeoIP / Chnroute / AdBlock 社区规则维护者**：为国内直连分流与广告拦截提供持续更新的公开规则数据。

---

## 针对 ZWRT 的定向修改与演进 (ZWRT-Specific Modifications)

相较于上游纯脚本版 `luci-app-flowproxy`（`1.0.3-r2`，`LUCI_PKGARCH:=all`），ZWRT 分支（当前 `2.0.0-r6`）围绕 **ZTE ZX279133 / ZX279132 路由器硬件特性、高吞吐 NPU 协同、LuCI 25.12 体验与低 CPU 开销** 进行了以下针对性修改：

1. **原生 C 核心引擎与 ZTE NPU / FPSM v4 硬件卸载协同（`src/`）**
   - 新增原生 C 组件：`flowproxy-engine`、`flowproxy-dns`、`flowproxy-health` 与 `flowproxy_npu.h`，替代部分高开销脚本路径。
   - 完成中兴 NPU 加速路径适配，并从早期 SE-DDR 方案演进迁移至 **FPSM v4** 共享内存架构，降低跨层耦合与内存占用。
2. **双栈 IPv6 策略与 O(1) AdBlock / 服务 IP 分流**
   - 支持 `aaaa_filter`、`divert` 等双栈 IPv6 分流治理模式。
   - 引入高性能 O(1) AdBlock 匹配、服务 IP 规则同步（`update_service_ips.sh`）与域名预热（`warm_domains.sh`）。
3. **规则链加固与 `ct_fastpath` 修复（`v2.0.0-r2` / `r3`）**
   - 完成 108-pass 审计加固，修复非对称 `ct-invalid` 数据包在 `ct_fastpath` 路径触发异常 `NFT_BREAK` 的问题。
   - 统一并恢复脚本 `0755` 可执行权限，补齐 `postinst` / `prerm` / `postrm` 升级与清理生命周期逻辑。
4. **LuCI 25.12 界面规范与响应式适配**
   - 对齐 OpenWrt / ImmortalWrt 25.12 LuCI 规范，统一模态弹窗、通知关闭行为、按钮类型语义、`Escape` 键安全处理及移动端响应式交互。
5. **守护进程低 CPU 抖动优化与规则下载回退修复（`v2.0.0-r6`）**
   - **`guard.sh`**：
     - 表存在性/自愈巡检改用 `nft -t list table inet flowproxy`（跳过巨量 `chnroute` / `service_ips` 集合元素全量序列化，单次耗时由 ~168ms 降至 ~13ms）。
     - 基于 `ls -li --full-time` 对 `/etc/config/flowproxy` 与 `/tmp/.uci/flowproxy` 生成配置指纹，仅在配置变更时通过 `/lib/functions.sh` 一次性重载 UCI、策略与出接口，消除每 5 秒重复 14 次 `uci get` 与 39 次 fork 的 `fp_policy_load`。
     - 在 `socks5` 探活模式下直接由 `flowproxy-health` 探测，跳过冗余的 `arping` 调用（`arp` 模式与 IPv6 `divert` 仍保留并支持 `auto` 接口重解析）。
     - 代数检查、DNS 就绪校验与间隔计时改用零 fork shell 内置读取与 `/proc/uptime`。
     - 真机（`star,sg350h`）实测：每 5 秒巡检周期 fork 数由 **81 → 9**（-88.9%），守护进程单周期 CPU 消耗下降 **~90%**，1 秒峰值 CPU 由 **20% → 4%**。
   - **`common.sh`**：`iface_supports_arp` 改用零 fork 读取 `/sys/class/net/<iface>/flags`，精简 `write_health_status` 目录与时间开销。
   - **`update_service_ips.sh`**：自动探测系统 `curl` 是否编译支持 `http`/`https` 协议；在精简版 `curl` 固件中自动回退至 `uclient-fetch` 或 `wget` 并校验响应体上限，解决 AdBlock 与服务 IP 列表更新持续失败重试的问题。

---

## 目录结构 (Directory Layout)

```text
luci-app-flowproxy/
├── Makefile                    # OpenWrt/LuCI 包构建定义与安装生命周期脚本
├── README.md                   # 本文档（来源说明、ZWRT 定制变更与致谢）
├── htdocs/                     # LuCI 前端视图 (flowproxy.js)
├── po/                         # 国际化翻译模板与简体中文翻译
├── root/
│   ├── etc/                    # UCI 默认配置、init.d 启动脚本与 uci-defaults 迁移脚本
│   ├── lib/upgrade/keep.d/     # sysupgrade 保留规则列表
│   └── usr/share/
│       ├── flowproxy/          # nft 规则生成、guard 守护、策略与规则更新脚本
│       └── luci/ & rpcd/       # LuCI 菜单声明、ACL 与 ucode RPCD 接口
└── src/                        # 原生 C 引擎 (flowproxy-engine / dns / health & NPU 头文件)
```

---

## 上游关系与问题反馈 (Upstream Relationship & Support)

- 本目录内容为 **[fxfall/ZWRT](https://github.com/fxfall/ZWRT)** 针对中兴平台维护的定制衍生版本，**并非**上游 `0x5826/openwrt-packages-extras` 的官方发布版本。
- 若在 ZWRT 固件中使用本插件遇到问题，请直接向 **[fxfall/ZWRT Issues](https://github.com/fxfall/ZWRT/issues)** 提交反馈并附带硬件型号与日志，**切勿因本定制版本的改动打扰上游作者**。
- 如需在通用 OpenWrt / ImmortalWrt 设备上使用原版纯脚本实现，推荐直接访问上游仓库 [`0x5826/openwrt-packages-extras`](https://github.com/0x5826/openwrt-packages-extras)。

---

## 开源协议与引用说明 (License, Attribution & Disclaimer)

### 开源协议 (License)

- **上游原始代码**：版权归原作者 **@0x5826** 及原仓库 [`0x5826/openwrt-packages-extras`](https://github.com/0x5826/openwrt-packages-extras) 所有。截至本文档编写时，上游仓库根目录未附带独立的 `LICENSE` 文件；若上游后续补充或变更许可协议，请以上游仓库最新声明为准。
- **ZWRT 定制修改与打包适配**：遵循 OpenWrt / ImmortalWrt 社区通行规范——系统脚本与 C 引擎部分遵循 **[GPL-2.0-only](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)**，LuCI 界面与适配层参考 **[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)**；各第三方规则与依赖组件仍沿用其各自原有许可证。

### 二次分发与引用规范 (Attribution Guidelines)

如果您基于本目录代码进行二次开发、打包或再分发，请遵循开源社区基本礼仪与许可要求：

1. 保留对原始上游仓库 [`0x5826/openwrt-packages-extras`](https://github.com/0x5826/openwrt-packages-extras)（作者 `@0x5826`）与本定制仓库 [`fxfall/ZWRT`](https://github.com/fxfall/ZWRT) 的出处署名及链接；
2. 清晰标注您所做的修改与差异，避免将衍生版本误导为上游或本项目的官方构建；
3. 遵守所涉各组件适用的开源许可证义务。

### 免责声明 (Disclaimer)

本软件按“现状”（**"AS IS"**）提供，不附带任何明示或暗示的担保（包括但不限于适销性、特定用途适用性及非侵权性担保）。本插件仅用于合法的家庭/实验网络路由治理、开发学习与技术研究，使用者须自行遵守所在国家或地区的法律法规，因不当使用造成的任何直接或间接损失均由使用者自行承担。
