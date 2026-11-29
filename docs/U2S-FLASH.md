# 刷机、救砖与 U2S 下载模式

> 本机是展锐平台，进 **U2S（Boot ROM）** 用 `spd_dump` 读写分区。本文记录实战中踩过的所有坑。

## 1. 进 U2S

### 1.1 首选：adb（最快，6 秒）

```powershell
adb reboot autodloader        # ← 注意拼写：auto-d-loader，中间有个 d
```

**`autodloader` 不是 `autoloader`。** 少一个 `d` 就只是普通重启，什么都不会发生 —— 这个错拼曾在这份文档里流传，害人反复试了很久。

出处：紫光展锐《下载工具使用指南 V4.4》1.4.5 节 —— "通过向 adb 口发送 `adb reboot autodloader` 指令，让设备枚举出下载口，进入下载模式"。

成功后 Windows 出现 **`SPRD U2S Diag (COM6/COM9)`**（串口号会变，不用管，
`spd_dump` 走 USB 自动找）。

### 1.2 备选：短接

adb 不可用时短接。本机三键法**不可靠**，实测只有短接稳定。

### 1.3 关键时序：spd_dump 必须先挂起，再触发设备

```powershell
# 1) 先挂起（它会一直等）
spd_dump.exe --wait 900 exec_addr 0x65012f48 `
  fdl fdl1-dl.bin 0x65000800 `
  fdl fdl2-dl.bin 0xb4fffe00 `
  exec w boot_a <文件绝对路径>

# 2) 再踢设备
adb reboot autodloader
```

反序（先进 U2S 再跑 spd_dump）会报 `usb_send failed (0/1)` —— 端口已经枚举但句柄是僵死的。

`CHECK_BAUD FAIL` 出现一次是正常的，第二次会成功。

**一次 BSL 会话只能做一件写操作**，做完设备停在 FDL2，下一次要重新
`adb reboot autodloader`。

## 2. spd_dump 工具链

需要三个文件（放在同一目录，且**工作目录必须是它们所在目录**）：

```
fdl1-dl.bin                          62 KB
fdl2-dl.bin                          1.0 MB
custom_exec_no_verify_65012f48.bin   96 字节   ← 缺了会报 "does not exist" 然后握手失败
spd_dump.exe
```

标准命令：

```powershell
spd_dump.exe --wait 900 exec_addr 0x65012f48 `
  fdl fdl1-dl.bin 0x65000800 `
  fdl fdl2-dl.bin 0xb4fffe00 `
  exec w <分区名> <文件名>
```

读分区：`exec r <分区名>`

## 3. ⚠️ 最重要的两条铁律

### ① 必须先挂起 spd_dump，再触发设备

```powershell
# 正确顺序
spd_dump.exe --wait 900 ... &   # 先挂起（15 分钟窗口）
# 然后三键插入
```

**反过来（先进 U2S 再跑 spd_dump）经常失败**，报 `usb_send failed (0/1)`。
原因：U2S 端口会"枚举但已死"，spd_dump 抢到一个僵死句柄。

补救：拔 USB，等端口消失（`Get-PnpDevice -PresentOnly | ? InstanceId -match 'VID_1782'` 为空），再重新挂起。

### ② 一次调用只发一条写命令

```powershell
# ✗ 绝对不要这样（会串分区）
exec w boot_b boot_b.bin w misc misc.bin reset

# ✓ 一次一条
exec w boot_b boot_b.bin
# 下次调用再发 reset
```

**真实事故**：`w boot_b X w misc Y reset` 把 boot_b 的内容写进了 boot_a，Magisk 直接失效。

### ③ `w boot_a` / `w boot_b` 会被解析成「当前活动槽」

**这是 2026-11-29 最惨的一次事故的根因。**

设备报 `Device is using slot b` 时，`w boot_a <file>` **实际写进了 boot_b**。
结果：Linux 的 boot_b 被安卓镜像覆盖，安卓的 boot_a 被 Linux 覆盖，
两个系统同时挂掉，而且切换插件报「未识别到 openwrt 镜像」—— 它说的是实话，
slot b 里确实没有 Linux 了。

**正确做法（按优先级）：**

```sh
# ① 最好：从 Linux / Android 的 root shell 直接 dd，明确设备节点
dd if=/tmp/boot_b.img of=/dev/block/by-name/boot_b bs=4096 conv=notrunc && sync
dd if=/tmp/boot_a.img of=/dev/block/by-name/boot_a bs=4096 conv=notrunc && sync
```

```powershell
# ② 只能在 U2S 里写时：用 write_parts_a / write_parts_b 强制指定槽位
exec write_parts_a <目录>     # 强制写 a 槽
exec write_parts_b <目录>     # 强制写 b 槽

# ③ 或者用 set_active 先把活动槽切成目标槽，再 w
exec set_active b
exec w boot_b <文件>
```

**每次写之前先看输出里那一行**：

```
Device is using slot a     ← 决定 w boot_a 落到哪个分区
```

**验证写入结果不要靠 w 命令回显**，用 sha256 对比两个分区：

```sh
sha256sum /dev/block/by-name/boot_a /dev/block/by-name/boot_b
```

> 注意：Linux 启动后 e5 init 会往 boot 分区写"启动成功 footer"，
> 所以 boot_b 的 sha256 会从刷进去时的 `740126e8…` 变成 `31787fbe…` —— 内核没变，
> 这是正常机制，比对时别被它骗了。

## 4. 正常流程 vs 异常流程

### 正常：一条命令搞定

```powershell
spd_dump.exe --wait 900 exec_addr 0x65012f48 `
  fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0xb4fffe00 `
  exec w misc misc.bin reset
```

### 大分区（6 GB 的 super）要单独跑

```
写入速率约 5–10 MB/s，super 6.2 GB 需要 10–25 分钟
→ 不要用管道收输出（缓冲看不到进度），改成重定向到文件
   Start-Process -RedirectStandardError $log
→ 看进度：Get-Content $log | Select-Object -Last 3
```

**判断是否还在工作**：看进程 CPU 增长（spd_dump 是忙等）
```powershell
$p=Get-Process spd_dump; $c1=$p.CPU; sleep 15; (Get-Process -Id $p.Id).CPU - $c1
# ≈15 秒 → 正在写；≈0 → 卡住了
```

## 5. 常见错误对照

| 报错 | 含义 | 处理 |
|---|---|---|
| `Waiting for connection (900s)` | 正常，等设备 | 三键 |
| `CHECK_BAUD FAIL` × 1–2 次 | **正常**，握手重试 | 不用管，后续出现 `CHECK_BAUD FDL1` 就成了 |
| `CHECK_BAUD FAIL` × 5 + `wrong command or wrong mode` | 握手彻底失败 | 见第 3 节铁律① |
| `usb_send failed (0/1)` | 端口僵死 | 拔线→等端口消失→重新挂起 |
| `custom_exec_no_verify_65012f48.bin does not exist` | 工作目录不对 | `-WorkingDirectory` 指到 fdl 文件所在目录 |
| `device removed, exiting` | 设备掉线 | 重来 |
| `load_partition: xxx, written: 0x...` | ✅ 成功 | — |

## 6. 救砖完整流程

```powershell
# 1. 确认电脑没有任何 VID_1782 设备残留
Get-PnpDevice -PresentOnly | ? { $_.InstanceId -match 'VID_1782' }

# 2. 挂起 spd_dump（写一个确定的、能开机的分区，比如 uboot 或 boot）
Start-Process spd_dump.exe -ArgumentList @(
  '--wait','900','exec_addr','0x65012f48',
  'fdl','fdl1-dl.bin','0x65000800',
  'fdl','fdl2-dl.bin','0xb4fffe00',
  'exec','w','boot_b','boot_b.bin','reset'
) -WorkingDirectory $dir -RedirectStandardError $log -PassThru

# 3. 三键（见第 1 节）

# 4. 看日志
Get-Content $log | Select-String 'written|FAIL|usb_send'
```

**短接法**（三键无效时）：拆机短接主板中部的两个金色测试点（靠中间那个 1.52 V，右侧那个 GND），电池拔出状态下操作。

## 7. 分区备份（必须做）

第一次拿到机器，**先全量备份 76 个分区**：

```powershell
foreach ($p in (Get-Content partitions.txt)) {
  spd_dump.exe --wait 60 exec_addr 0x65012f48 `
    fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0xb4fffe00 `
    exec r $p
  Move-Item "$p.bin" "backup\$p.bin"
  Start-Sleep 2
}
```

- 全部 76 个约 8.4 GB
- **跳过 userdata**（26 GB，且每次进 Android 都会被格式化，没有备份价值）
- 打包成 7z 放另一块盘：`NX302J_FULL_BACKUP.7z`（约 5.9 GB）

配套要留的文件：
```
pgpt.bin            GPT 分区表（换盘/重建分区时必须）
partition.xml       分区布局描述
nx302j_kernel.config   内核配置（编内核的基线）
misc_original.bin   misc 原始内容
```

## 8. 危险操作清单

| 操作 | 后果 | 备注 |
|---|---|---|
| 写 `trustos`（未去 AVB 的） | Linux 无法启动（AVB 拒绝） | 保留已打补丁的 trustos |
| 写 `uboot` | 变砖 | 除非有完整备份 |
| 跑厂商包的 `write_parts .\` | 恢复原厂 AVB + 覆盖所有分区 | **绝对不要用** |
| `mkfs` 写错分区号 | 数据全没 | 先 `blkid` 确认 |
| 在 Android 启动时保留 Linux 数据分区 | 被重格式化 | userdata 归 Android 管 |
