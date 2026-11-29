# 小牛（畅行60 / ZTE 7552N）内核维护手册

> 目标不是追新内核，而是**哪天上游都停了，自己还能给这台机器编内核、刷进去、救回来**。
> 所以这里写的第一件事是「每块代码是谁的」，第二件才是「怎么编」。

---

## 0. 这台机器是什么

| 项 | 值 |
|---|---|
| 零售名 | 努比亚小牛 / 中兴畅行60 |
| 型号 | NX302J（ZTE 内部 P720S20 / 7552N） |
| 主板代号 | **changxing60** |
| SoC | 展锐 UMS9620 / T760（8 核 aarch64） |
| 内存 | 11.7 GB |
| 存储 | UFS 3.1，**4Kn 扇区** |
| 屏幕 | 480×854 MIPI |
| 分区方案 | A/B 双槽，Android 在 slot a，Linux 在 slot b |

关键分区（实测）：

```
misc     = /dev/sda3     BCB 在偏移 2048，32 字节
boot_a   = /dev/sda39
boot_b   = /dev/sda40
userdata = /dev/sda76
e5root   = /dev/sda77     Linux 根文件系统（ext4）
```

> ⚠️ 运行时 `/dev/block/by-name/boot_b` 的映射是错的，按内容（`ANDROID!` 魔数）确认，不要信名字。

---

## 1. 代码归属 —— 我们是站在别人肩膀上的

**内核不是我们写的。** 下面每一块都标了真正的作者，出问题先去找对应的上游。

### 1.1 内核源码

| 内核线 | 出处 | 说明 |
|---|---|---|
| **5.4.254** | **ZTE**（GPL 公布）<br>镜像 `dikeckaan/zte-ums9620-kernel-5.4.254` | 原厂 Android 12 内核，**冻结不再变**。原始镜像来自 `Enceka/android_kernel_zte_ums9620_mifi_u30air` |
| **6.18.x** | **e5 项目** `Enceka/linux-lts-e5`（重定向到 `sprd-linux-devs/linux`）分支 `e5-6.18` | 把展锐厂商驱动移植到 mainline 6.18 |
| **7.2.x** | 同上，分支 `e5-7.2` | 7.2 系列已在 **7.2.15** 结束，上游不再更新 |
| **7.3.x** | **kernel.org** + **dikeckaan/mu300-linux** 的 `upstream/` 移植层 | 当前 stable 线（7.3.6） |

### 1.2 板级适配

| 组件 | 出处 | 内容 |
|---|---|---|
| `devices/changxing60/` | **kanoqwq/e5-linux** | 板级补丁脚本、配置片段、模块清单 |
| `mainline-7552n/` | **6Leokk/changxing60-linux** | 7552N 相对 F50/U30 Air 的两块差量：UFS 配置 + 厂商 DTB 增量补丁 |
| `upstream/` | **dikeckaan/mu300-linux** | UMS9620 的 mainline 移植层（补丁 + 构建脚本 + 约 360 模块清单） |

### 1.3 用户态 / 面板 / 工具

| 组件 | 出处 |
|---|---|
| 中文 LuCI 面板、状态看板、短信面板 | **humanxp/changxing60-openwrt-tools**、**6Leokk/zte7552n** |
| rootfs、OpenWrt 集成 | **e5 项目**、**6Leokk** |
| boot 镜像工具（`mkvendorboot.py`、`wrap-image.py`） | **mu300-linux**、**6Leokk** |

### 1.4 我们（本仓库）做了什么

只做「把它在这台机器上跑通」这件事：

```
1. 让 e5 的 7.2 树在 changxing60 上编出来并启动
   - 面板补丁改成双锚点（devm_kzalloc / devm_drm_panel_alloc）
   - of_gpio.h → gpio/consumer.h 全树替换
   - 补丁应用改成容错（失败不中断，一次列全）
   - tools/cc 包装器压掉新版 gcc 的 -Werror
   - 暂关 4 个 7.2 编不过的驱动：panfrost / bq2560x / axs15205 / spi-sprd
2. WiFi 驱动 7.3 适配 9 处（cfg80211 cookie 改值传递、dma_capable 加 attrs）
3. 不动点迭代模块加载器（设备上没有 depmod，242 个模块四轮加载完）
4. BCB 槽位管理与回滚纪律
5. 383 冲突的 merge 实验（结论：这条路不通，见 §5）
6. 这份文档
```

---

## 2. 三条内核线，各能干什么

| | **5.4.254 原厂** | **6.18.54**（当前运行） | **7.3.6** |
|---|---|---|---|
| 源码稳定性 | 冻结，永不失效 | LTS，跟 kernel.org | stable，会往前滚 |
| CPU 调频 | ✅ | ✅ | 未移植 |
| 充电管理 | ✅ | ✅ | 未移植 |
| 触摸 | ✅ | ✅ | 未移植 |
| 内屏显示 | ✅ | ✅ | 未移植 |
| WiFi AP | ✅ | ✅ | 待验证 |
| 5G 蜂窝 | ✅ | ✅ | 待验证 |
| 维护负担 | **零** | 低 | 高 |

**结论：5.4.254 是兜底，6.18.54 是当前可用，7.3 是实验。**

---

## 3. 怎么编

三条线都在 `.github/workflows/` 里，跑在 arm64 runner 上。

### 3.1 5.4.254（原厂底座）

```yaml
workflow: build-54-vendor.yml
克隆: dikeckaan/zte-ums9620-kernel-5.4.254      ← ZTE GPL 源码
     6Leokk/changxing60-linux @ mainline-5.4    ← 板级配置 + 18 个补丁
构建: kernel/device.config + changxing60-linux.fragment
      clang + LLVM ThinLTO
```

### 3.2 6.18.54（当前运行）

```yaml
workflow: build-changxing.yml   target=618
克隆: Enceka/linux-lts-e5 @ e5-6.18             ← e5 内核树
      Ximingyue200/e5-linux @ build/73main-test  ← 板级脚本（我们修的）
构建: python3 devices/changxing60/build-kernel.py
      --base-config configs/changxing60-6.18.config
```

### 3.3 7.3.6（实验）

```yaml
workflow: build-changxing.yml   target=73     或 build-73-changxing.yml
克隆: dikeckaan/mu300-linux                    ← UMS9620 移植层
     6Leokk/changxing60-linux @ mainline-5.4   ← 7552N 差量
构建: KV=7.3.6 + mu300-mainline.config + config-7552n.config
```

---

## 4. 怎么刷 / 怎么回滚

### 4.1 设备上的分区纪律（**2026-11-29 踩过的坑**）

```
boot_a (sda39)  ← ★ 安卓的启动分区。绝对不要往这里写 Linux 内核。
boot_b (sda40)  ← Linux 的启动分区（e5 init 日志：linux_slot=b linux_boot=/dev/sda40）
```

> **血的教训**：曾把 Linux 内核写进 sda39，结果安卓被覆盖。
> 现象是面板「切换到 Android」之后启动的还是 Linux，看起来"切不回去"。
> 安卓系统本身没事（super / userdata / vendor_boot_a 都完好），只是启动内核被换了。
>
> 恢复：
> `sh
> # boot_a.bin 是 2026-11-27 全量备份里的原始安卓启动镜像（64 MB，sha256 176329db…）
> dd if=/tmp/boot_a_orig.img of=/dev/sda39 bs=4096 conv=notrunc
> sync
> # 校验：分区 sha256 应与源文件一致，头部应为 "ANDROID!"
> `
>
> **Linux 内核永远只写 sda40。**

### 4.2 写内核

```sh
# 设备上（SSH 到 192.168.9.1，用户 root）
cd /tmp && wget -O new.img http://192.168.9.2:8000/boot.img
dd if=/tmp/new.img of=/dev/sda39 bs=4096 conv=notrunc
sync
```

### 4.3 切槽（BCB，misc 偏移 2048）

32 字节结构：`suffix[4] | "BCAB" | version[4] | slot_a | pad | slot_b | pad[13] | CRC32`

字节含义：`bit0-2` 剩余重试次数，`bit3` 成功标志，`bit4-7` 优先级。

```sh
# 让 slot a 试启动（3 次机会后自动回退 b）
python3 -c "import struct,zlib,os
f=open('/dev/sda3','r+b',0);f.seek(2048);d=bytearray(f.read(32))
d[12]=0x3f; d[14]=0x9e
struct.pack_into('<I',d,28,zlib.crc32(bytes(d[:28]))&0xffffffff)
f.seek(2048);f.write(bytes(d));f.flush();os.fsync(f.fileno());f.close()"

# 让 slot b（已知可用）优先
#   d[12]=0x8e  d[14]=0x9f
```

> ⚠️ 每次成功启动后，rootfs 里的 e5 init 会把 BCB **改写回它自己的默认值**
> （`slot_a=0x9e slot_b=0x2f`）。所以手动改 BCB 只对**下一次**启动有效。

### 4.4 救砖（唯一可靠的办法）

三槽都起不来时，用 U2S + spd_dump：

```powershell
# 每次只写一个分区，写完 reset
spd_dump.exe --wait 200 exec_addr 0x65012f48 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0xb4fffe00 exec w misc misc_final_b.bin reset
```

`misc_final_b.bin` 在 `recover/` 里，作用是把 BCB 强制指回 slot b。

> ⚠️ U2S 会清空内存 → **ramoops 日志丢失**。想留崩溃现场，先用普通重启读 pstore。

### 4.5 崩溃现场怎么看

```sh
# 设备上
cat /sys/fs/pstore/dmesg-ramoops-0
cat /sys/fs/pstore/console-ramoops-0
```

`ramoops@fff80000`（256 KiB）实测可用，**普通重启/按键重启都保留**。

> ⚠️ 绝对不要在 cmdline 里加 `pstore.backend=pstore_blk`，那会顶掉 ramoops。
> 只用 `pstore_blk.blkdev=/dev/sda51` 这种形式。

### 4.6 模块加载（没有 depmod 的情况）

设备上只有 `kmodloader`，没有 `depmod`，也没有 `modules.dep`。用不动点迭代：

```sh
# 已装为 /etc/init.d/e5-loadmods，开机自动跑
sh /usr/libexec/e5-loadmods /lib/modules/$(uname -r)
```

原理：反复扫全目录，能 insmod 的就加载，直到一轮没有新增。242 个模块四轮收敛。

---

## 5. 排错记录（2026-11-28 ~ 29）

### 5.1 6.18 → 7.2 成功

13 轮 CI 修完所有编译问题，产出的 7.2.11 **能启动**（12 秒到网络，WiFi AP 正常，242 模块全加载）。

但**功能不完整**：

```
cpufreq   编不过（freq_qos API 变化）→ 已关闭 → 面板显示"CPU 调频驱动尚未就绪"
bq2560x   依赖 7.x 已删除的 legacy GPIO API → 已关闭
axs15205  同上 → 已关闭
spi-sprd  同上 → 已关闭
panfrost  两套补丁重复插入 → 已关闭
```

### 5.2 7.2 → 7.3 失败（重要结论）

试过把 e5 的厂商树 merge 到 7.3.0：

```
383 个冲突文件
  其中厂商相关只有 3 个（sprd-dma / sc27xx-spi / pwm-sprd）
  其余 380 个是 mainline 自己 7.2→7.3 的变更
```

**但这条路不通**，原因：

```
e5 的树对 1129 个 mainline 文件做过修改。
7.2→7.3 主线又改了这些文件。
merge 时无论取哪一边都会破坏一致性：
  取 7.3 → e5 的依赖（如 mm->sc_stat）找不到
  取 e5  → 7.3 的 API（如 NF_FLOW_PENDING）对不上

每轮编译都会冒出新的失败文件，是个移动靶：
  第 5 轮  kernel/sched/fair.c, kernel/bpf/*, kvm
  第 6 轮  kvm_host.h
  第 9 轮  kernel/bpf/*, fs/exec.c, clk/sprd/pll.c
  第 10 轮 kernel/fork.c, kernel/exit.c, net/core/dev.c
```

**结论：跨大版本（7.2→7.3）应该由上游（e5 / mu300）做，不是在本地 merge。**
上游的做法见 `e5-7.2` 分支最后 12 个提交——全部是 2026-10-19 一天内完成的 API 适配。

### 5.3 踩过的坑（都有解）

| 现象 | 原因 | 解 |
|---|---|---|
| 补丁应用 rc=1 被判失败 | 7.2 上游已有同名文件 | 接受 `rc in (0,1)` |
| `Unexpected P720S20 panel allocation` | 7.2 改用 `devm_drm_panel_alloc` | 面板补丁加第二锚点 |
| `test.c:399: -Werror=misleading-indentation` | 新版 gcc 太严 | `tools/cc` 包装器加 `-Wno-error` |
| `fixdep Error 127` | 构建用 `LLVM=1`，缺 clang | 容器装 clang/lld/llvm |
| `linux/of_gpio.h not found` | 7.x 删除了这个头 | 全树扫替换成 `gpio/consumer.h` |
| `module-order.txt` 里的模块不存在 | 驱动被关了 | 从清单里删掉 |
| 模块加载 0 个 | initramfs 还是 6.18 的模块 | 装到根分区 + 不动点迭代 |
| BCB 试启动 3 次后回退 | 试启动次数用完 | 标记 `successful`（`0x9f`） |
| GitHub Actions 不触发 | e5-linux 仓库的 Actions 被禁用 | 换到 t760 仓库跑 |
| workflow 上传后不注册 | 必须在**默认分支** | 推到 main |
| 补丁 git 读不了 | PowerShell 的 `>` 写成 UTF-16 | 用 Python 写字节流 |
| `git show HEAD:文件` 失败 | CI 里补丁只 apply 没 commit | apply 后 `git add && git commit` |

---

## 6. 当前状态（2026-11-29 深夜）

```
Linux     6.18.54-changxing60-bringup4      模块 217，WiFi AP，31 接口
安卓      Android 13 / 5.4.276              Magisk root 已恢复（su -c id → uid=0）
boot_a    e8b4db2a…  安卓 + Magisk 31.1 现打补丁
boot_b    740126e8…  Linux 6.18.54
切换      面板正常，两个方向都通
```

### 6.1 2026-11-29 那一夜的三个致命坑（都已修好）

**① `adb reboot autoloader` 是错的，正确是 `autodloader`**

中间有个 `d`。少一个字母就只是普通重启，什么都不会发生。
这个错拼曾在 `kick-u2s.ps1`、`NX302J-OpenWrt移植记录.md`、`tou2s.sh` 里共 12 处
被标成"已验证"，实际一直是靠短接蒙对的。已全部改正。

```
adb reboot autodloader      →  6 秒进入 U2S，实测
```

出处：紫光展锐《下载工具使用指南 V4.4》1.4.5 节。

**② `w boot_a` / `w boot_b` 会被解析成「当前活动槽」**

设备报 `Device is using slot b` 时，`w boot_a <安卓镜像>` **实际写进了 boot_b**。
后果是连锁的：

```
boot_b 里的 Linux 被安卓镜像覆盖
  → 进不了 Linux
  → 切换插件报「未识别到对应机型 openwrt 镜像」   ← 它说的是实话
     而人以为"插件坏了"，其实是分区里真的没有 Linux 了
```

正确做法见 §4.1。核心：**优先从 root shell 直接 dd 明确节点**，不要靠 `w` 猜。

**③ e5 init 会往 boot 分区写"启动成功 footer"**

Linux 启动成功后 `boot_b` 的 sha256 会从 `740126e8…` 变成 `31787fbe…`。
**内核没变**，这是 e5 的启动确认机制。比对 hash 判断"是否被刷坏"时别被它骗。

### 6.2 安卓 root 的完整流程（不需要点 App）

Magisk 的 `libmagiskboot.so` 里就是打补丁的工具，可以直接从 APK 抽出来在手机上跑：

```powershell
# 1) 抽工具（APK 里 arm64 的 lib*.so 就是可执行文件）
#    libmagiskboot.so → magiskboot    libmagisk.so → magisk
#    libmagiskinit.so → magiskinit    libinit-ld.so → init-ld
#    assets/boot_patch.sh + util_functions.sh
adb push <这些文件> /data/local/tmp/magisk_patch/
adb push boot_a.bin /data/local/tmp/magisk_patch/
adb shell "chmod -R 755 /data/local/tmp/magisk_patch"

# 2) 跑补丁
adb shell "cd /data/local/tmp/magisk_patch && ASH_STANDALONE=1 sh boot_patch.sh boot_a.bin"

# 3) 回读 new-boot.img，然后写进 boot_a（见 §4.1）
```

关键点：
- 补丁脚本会报三行 `Failed to patch` —— 那是内核 hexpatch 步骤，本机用不上，无害
- 必须用**当前固件的原厂 boot_a** 当输入，别用备份里别人固件打的旧补丁
- 打完后 `RAMDISK_SZ` 会从 1488571 变成 1178936（约 -310 KB），这是正常的

### 6.3 spd_dump 里几个之前不知道的命令

```
verity {0,1}              禁用/启用 Android 10+ 的 dm-verity
set_active {a,b}          设置 VAB 活动槽
write_parts_a / _b        强制写入指定槽位（绕过"w 跟活动槽"的坑）
wof part offset FILE      写分区指定偏移
wov part offset VALUE     写数值到分区偏移
part_size / check_part    查分区大小 / 是否存在
--kick / --kickto <0-127> boot_diag → cali_diag → dl_diag 的推进方式
```

### 6.4 待办

```
□ 5.4.254 构建跑通并留一份镜像备份（CI 已成功过一次，Image 30.5 MB）
□ 把 cpufreq 的 7.2 修复做出来（freq_qos API）
□ bq2560x / axs15205 / spi-sprd 的 7.x legacy GPIO 移植
□ 7.3 交给上游（给 kanoqwq/e5-linux 提 issue 请求 e5-7.3）
```

---

## 7. 上游链接

| 项目 | 地址 |
|---|---|
| e5 内核树 | https://github.com/sprd-linux-devs/linux |
| e5 用户态 | https://github.com/kanoqwq/e5-linux |
| mu300（F50/U30 Air） | https://github.com/dikeckaan/mu300-linux |
| 畅行60 | https://github.com/6Leokk/changxing60-linux |
| 畅行60 工程日志 | https://github.com/6Leokk/zte7552n |
| 畅行60 工具/发行版 | https://github.com/humanxp/changxing60-openwrt-tools |
| ZTE 5.4.254 源码 | https://github.com/dikeckaan/zte-ums9620-kernel-5.4.254 |

---

*本文档由排查过程整理，所有命令均为实测。归功于 ZTE、Enceka、kanoqwq、dikeckaan、6Leokk、humanxp 及 mu300/e5 社区。*
