# 努比亚小牛（T760 / UFS3.1）→ 无头 OpenWrt 旁路由 移植方案

> 目标设备：努比亚小牛 5G（Unisoc **T760**，12GB RAM + 256GB **UFS3.1**，USB3.1）
> 目标形态：拆机取 主板 + 尾插小板 + 电池板，塞入 Cudy TR3000 外壳，作为 **5G 上联 + 旁路由 + 迷你服务器**
> 参考资产：[mu300-linux](https://github.com/dikeckaan/mu300-linux)（T760/UMS9620 上游移植）、[UFI-TOOLS](https://github.com/kanoqwq/UFI-TOOLS)（刷机工具）、[mu300-1t-ufs](https://github.com/Ximingyue200/mu300-1t-ufs)（U30 Air UFS 适配）

---

## 1. 结论先行

展锐 5G 的难点（SIPa 数据通道 / modem 加载 / 核间通信）在 `mu300-linux` 上游已经开源，**T760 不需要从零逆向**。真正的工作量是"设备适配"：

```
内核：mainline 6.18/7.2 + T760 DTS + UFS 补丁 + sprd_modem 模块
系统：OpenWrt rootfs + unisoc-modem（LuCI）+ sipa_eth 作为 WAN
无头：裁掉显示/触摸/相机，保留 USB/PMIC/热
工具：给 UFI-TOOLS 增加小牛设备识别与刷入流程
```

## 2. 资产盘点

| 资产 | 内容 | 用途 |
|---|---|---|
| `mu300-linux/upstream/modules/sprd_modem/sipa_v3` | SIPa 数据通道（sipa_eth/sipa_usb/sipa_core）| **WAN 的核心** |
| `.../sipc` | spipe/sblock/sbuf 核间通信 | modem 控制 |
| `.../modem_loader` | 基带加载 | 启动 CP |
| `.../mailbox` | Unisoc mailbox（phy r1/r2）| 中断/消息 |
| `.../trusty` | TEE IPC | 安全侧通信 |
| `.../sipa_delegate`、`seth`、`power_manager` | AP 侧转发/供电 | 数据面 |
| `mu300-linux/openwrt/luci-app-mu300` | unisoc-modem 脚本 + LuCI | 5G 管理 |
| `mu300-linux/kernel/patches/*` | sipa 补丁 | 内核适配 |
| `mu300-1t-ufs/patches/0022-ufs-sprd-accept-the-firmware-dt.patch` | UFS 认固件 DT | UFS3.1 启动 |
| `UFI-TOOLS` | Android 刷机工具 | 用户侧刷入 |

## 3. 目标架构

```
┌──────────────── 小牛主板（无屏，OpenWrt）────────────────┐
│  T760 ── SIPa ── 5G Modem（CP）                          │
│    │                                                     │
│    ├── USB3.1 ── 2.5G USB 网卡（可选，有线旁路由）        │
│    ├── USB3.1 ── Cudy TR3000 WAN（USB 网卡/RNDIS）        │
│    └── 服务：OpenList / qBittorrent / AdGuardHome / Docker│
└──────────────────────────────────────────────────────────┘
              │ USB / 有线
        Cudy TR3000（AP + 交换）
```

两种接法：

- **A. 小牛当网关**：小牛跑 OpenWrt 做 NAT/代理，Cudy 设为 AP 模式（LAN 接小牛）
- **B. 小牛当猫**：小牛 USB 网络共享给 Cudy 的 WAN，Cudy 负责路由/AP，小牛跑服务

## 4. 移植阶段

### Phase 0：信息提取（拿到机器先做）

```bash
# 系统
adb shell getprop ro.product.model ro.board.platform ro.soc.manufacturer
adb shell uname -a

# DT / 分区
adb shell 'ls /proc/device-tree | head'
adb shell 'ls /dev/block/by-name | sort'

# vendor 组件（sipa）
adb shell 'ls /vendor/lib64 | grep -i sipa'
adb shell 'ls /vendor/bin | grep -iE "sipa|modem|sendat|AT"'
adb shell 'ls /vendor/etc/init | grep -iE "sipa|modem|ril"'
adb shell 'ls /vendor/firmware | grep -iE "modem|md|gnss"'

# 内核模块
adb shell 'ls /vendor/lib/modules 2>/dev/null; ls /vendor_dlkm/lib/modules'

# 分区备份（关键！）
adb shell 'su -c "dd if=/dev/block/by-name/boot of=/sdcard/boot.img"'
# vendor_boot / vendor / modem / md1img / persist / super ...
```

**产出**：`boot.img`、`vendor_boot.img`、`vendor.img`、`modem/md1img`、`persist`、DT、模块清单。

### Phase 1：内核（mainline）

```
1. 取 mu300-linux 的 mainline 6.18/7.2 树
2. 写 t760-xiaoniu.dts：
   - UFS 节点（对照 U30 的 ufs-sprd 补丁：compatible/resets/syscon）
   - USB3.1（dwc3）、PMIC、热区、mailbox
3. 应用 UFS 补丁（mu300-1t-ufs/patches/0022）
4. 编译 sprd_modem 模块（sipa_v3/sipc/modem_loader/mailbox/trusty）
5. 确认启动到串口/网络 shell（无屏）
```

### Phase 2：系统（OpenWrt）

```
1. rootfs：参考 mu300-linux/openwrt/（board.d、init.d、luci-app-mu300）
2. 组件：
   - sipa_eth* 作为 WAN（参考 U30：proto=mu300cell 或 unisoc_modem 脚本）
   - modem 固件放到 /lib/firmware，加载路径按小牛分区名调整
   - unisoc-modem 脚本适配（cell/at/boot-replay 等）
3. 验证：sipa_eth 起、能拿到运营商 IP、能上网
```

### Phase 3：无头化 / 电源 / 散热

```
- 去掉 display/touch/camera 驱动与 init 服务
- 电池：拆电池，BMS 板 + 4.2V 稳压直供（或 USB-C PD 诱骗）
- 温控：散热铜箔/石墨 + 壳内风道；5G PA 与 T760 分开放
- 调试：USB-C UART（若引出）或 USB gadget 网卡 + ssh
```

### Phase 4：刷机工具

```
给 UFI-TOOLS 增加：
- 设备识别（小牛 model/分区表）
- 刷入流程（boot/vendor_boot/rootfs，AVB/noavb 处理）
- 备份/还原入口
```

## 5. 风险与对策

| 风险 | 对策 |
|---|---|
| T760 与 UMS9620 的 DT 差异 | 先跑通 U30 内核，再逐节点对比 |
| modem 固件版本不匹配 | 保留原厂 modem 分区，先不改固件 |
| sipa 驱动版本差异（v1/v3 phy） | 上游有 sipa_sys_phy v1/v3，按 DT 选 |
| 无头启动失败（依赖 display）| 串口日志 + minimal dts |
| 电池直供不稳 | 稳压模块 + 电容；监控 reboot 原因 |
| 刷坏 | 保留全分区备份；9008/EDL 兜底 |

## 6. 验收清单

- [ ] 内核启动，串口/网络 shell 可登
- [ ] UFS3.1 挂载 rootfs，读写正常
- [ ] sipa_eth 出现，5G 驻网，能上网
- [ ] USB3.1 host 可用（接 2.5G 网卡/存储）
- [ ] WiFi 可选（驱动可用则开 AP）
- [ ] 24h 烤机：温度、断流、重启
- [ ] 放入 Cudy TR3000 壳后网络正常
- [ ] 旁路由功能（clash/AGH）正常

## 7. 待确认

1. 小牛 T760 的 modem 是否与 U30 同代 SIPa（拿 vendor 组件比对）
2. UFS 控制器 DT 名是否与 U30 相同（决定补丁是否直接可用）
3. 小牛 OpenWrt 参考：E5 社区包的 DTS/内核配置能否拿到
4. UFI-TOOLS 是否已有 T760 机型分支

## 8. 参考

- https://github.com/dikeckaan/mu300-linux
- https://github.com/kanoqwq/UFI-TOOLS
- https://github.com/Ximingyue200/mu300-1t-ufs
- https://github.com/Ximingyue200/y700-elden-notes
