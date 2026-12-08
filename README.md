# HackiOS on Xiaomi Mi 6（sagit）— 项目交接说明

**系统**：iPadOS 18.7.10 / 22H374（arm64）
**设备**：Xiaomi Mi 6（sagit，msm8998 / SDM835）
**最后更新**：2026-12-08

> 项目状态：**已暂停**。当前能开机进入 PreBoard 的"上滑升级"页，但**触摸无法触发任何操作**。
> 镜像已清空（除 `boot-sagit-edk2.img`），恢复时需按本文第 1 节重新构建。

---

## 1. 怎么刷入镜像

整个流程**不写分区**，全部靠 `fastboot boot` 直接引导，所以不会把手机刷死。

### 1.1 前提

- 电脑：Ubuntu（VMware 共享目录挂载在 `/mnt/hgfs/hackios`）
- 手机：解锁 bootloader，能进 fastboot
- 共享目录里有：
  - `boot-sagit-edk2.img` —— **UMS 引导镜像（必需，已保留）**
  - `LinuxSimpleMassStorage.efi` —— UMS 的 UEFI payload
  - `scripts/usb-storage.py`、`scripts/apfs-cow.py`、`scripts/apfs-apply.sh`
  - `build/apfs/apfs-image` —— APFS 读写工具

### 1.2 标准四步

**第 1 步 进 UMS（把手机的 APFS 分区当 U 盘暴露给电脑）**

```
sudo fastboot boot /mnt/hgfs/hackios/boot-sagit-edk2.img
```

**第 2 步 启动 UMS 导出**

```
python3 /mnt/hgfs/hackios/scripts/usb-storage.py start --no-uart --payload /mnt/hgfs/hackios/LinuxSimpleMassStorage.efi
```

看到 `exporter_ready: true`、`success: true` 即成功。此时 `/dev/sdX` 出现。

**第 3 步 应用补丁 overlay（一条命令搞定 plan → validate → apply）**

```
sudo bash /mnt/hgfs/hackios/scripts/apfs-apply.sh /mnt/hgfs/hackios/<overlay目录> <标签>
```

脚本会依次执行并**在 validate 失败时自动中止**（不会写坏分区），成功时打印 `== DONE` 和备份目录。

**第 4 步 引导 iOS**

```
sudo fastboot boot /mnt/hgfs/hackios/boot-sagit-<版本>.img
```

### 1.3 重要注意事项

| 项目 | 说明 |
|---|---|
| **trust cache 必须匹配** | 写进系统卷的守护进程二进制，其 cdhash 必须在当前 boot 镜像的 trust cache 里，否则该进程起不来、整机卡死（backboardd 尤其致命） |
| **overlay 必须一次 apply 到底** | plan / validate / apply 要在同一次 UMS 会话内完成；中途开机后块布局变化，旧 delta 会报 `source structure changed at block 0` |
| **不要改 backboardd 的启动路径** | `0x10000d174` 这个函数在启动期也会执行，任何改动都会导致 `checkin with service: backboardd` 失败（已试三次，全挂） |
| **改过的 app 二进制能否运行尚未干净验证** | 见第 3.4 节 |
| 备份 | `apfs-apply.sh` 会在 `<标签>-backup` 留备份，可用于回滚 |

### 1.4 如何重新构建 boot 镜像

CI：`IloveMita-cx/ios_sagit`，分支 `codex/sagit-t-routing-sample`
工作流：`.github/workflows/build-sagit-boot.yml`（约 35 分钟一轮）

- 推送到该工作流文件本身才会自动触发；改驱动/工具后需手动 `workflow_dispatch`
- 产物 artifact：`boot-sagit`（boot 镜像）、`input-client`（inputctl）、`kernelcache`
- 自定义二进制通过 `firmware/preboard/<name>` 提交，并在工作流 `--trust-file` 列表（约 535–552 行）登记

---

## 2. 我们解决了什么

### 2.1 触摸驱动碎片化（真实成果）

原始驱动把传感器空帧直接当作抬起，一次物理滑动被切成多段短促触点，边缘识别器永远看不到"从底边起笔 + 足够位移"。

**修复**：`drivers/input/SynapticsTouch` 增加 100 ms 空帧时间宽限——空帧不再透传为抬起，而是在 100 ms 内桥接为持续接触。

**实测结果**：一次滑动 = 一次接触 = 从 `y=1.0000` 连续到 `y≈0.0`，300–1600 ms，单次 down/up；
计数 `TouchInputReports 16 → 6243`、`TouchDown 0 → 67`、`TouchUp 0 → 67`、`TouchBridgedFrames 0 → 523`。

### 2.2 系统卷补丁能力（基础设施成果）

- **可替换 decmpfs 压缩文件**：改造 `tools/apfs-image`，支持替换带 `com.apple.ResourceFork` 的压缩文件（删除 `com.apple.decmpfs` xattr、清 inode 压缩标志、保留 ResourceFork），并通过 `apfsck` 校验。
- **本地解压 decmpfs**：按块扫描 zlib 流，解出 `PreboardService`(74,432 B)、`datamigrator`(255,360 B)、`backboardd`(1,260,544 B)。
- **重算 CodeDirectory 页哈希**：保留 identifier / requirements / entitlements，只重算 `nCode` 页的 sha256，使修改后的二进制签名自洽。
- **一条命令 apply**：`scripts/apfs-apply.sh`（plan → validate → apply，validate 失败即中止）。

### 2.3 完整验证了触摸投递链路（关键排除成果）

逐层验证，全部正常：

| 层 | 证据 |
|---|---|
| 传感器 → 驱动 | RMI4 读数正常，连续触点数据完整 |
| 驱动 → IOHIDEventDriver | `collectionDispatch=1`，事件树完整 |
| BackBoard 服务匹配 | `Built-In=1`、`DisplayIntegrated=1`、`DigitizerCollectionDispatch=1` |
| BackBoard 命中测试 | 58 562 条 `hitTest` 记录，全部解析出 `contextID` + `clientPort` |
| BackBoard → app | **0 条** `Missing destination for hit tested context`（从未丢弃） |
| 合成滑动送达 | `INPUT_HID_SWIPE … status=0x0 released=1 delivery_verified=1`（80/150/300 ms 全通） |
| UIScene 状态 | `persistentIdentifier: com.apple.PreBoard; activationState: UISceneActivationStateForegroundActive` |
| app 存活 | 崩溃报告 301 份数量长期不变，**无 `stacks+PreBoard`**，进程未被 watchdog 判死 |

### 2.4 完整逆向了 PreBoard 的手势链（静态成果）

```
UIScreenEdgePanGestureRecognizer  (action = @selector(_handleEdgeSwipe:), setEdges: 4)
  └─ _handleEdgeSwipe:  @ 0x100001eb0
       cmp recognizer.state, #3 (Ended)
       b.ne → 直接 return
       tail-call objc_msgSend(self, "_pushPasscodeView")

UITapGestureRecognizer (action = @selector(_handleHomeButtonPressed:), numberOfTapsRequired = 1)
```

- `gestureRecognizerShouldBegin:` @ `0x100002ae0` = `mov w0,#1; ret` —— **无条件允许**
- 没有任何类实现 `gestureRecognizer:shouldReceiveTouch:` / `shouldReceiveEvent:` —— **不存在这两道闸门**
- 识别器挂在 `PBASimpleLockScreenView`（类对象 `0x1000250b8`），用 `initWithFrame:CGRectZero` 创建
- 目标动作 `_pushPasscodeView`（selref `0x1000237b8` → 字符串 `0x10001267c`）

### 2.5 摸清了 BackBoard 的系统手势判定（静态成果）

`systemGesturesPossible` 的判断位于 `0x10000d174`（3800 字节，引用
`BKSHIDEventDigitizerPathAttributes` / `BKSHIDEventDigitizerAttributes` / `BKSHIDEventDeferringToken`）：

```c
x8 = contact->_hitTestSecurityAnalysis;      // BKTouchContact +0x110
if (x8) { x0 = msgSend(contact->_hostingChain /* +0x120 */); x0 = claimAutoreleased(); }
w8 = x0 ? [x0 + 8] : 0;
w9 = arg3->field8;                            // 来自 IOHIDEventGetIntegerValue(event, 0x0B001B)
w21 = (w8 == w9);                             // → systemGesturesPossible
```

`BKTouchContact` 的 ivar 布局（本地解析 `__objc_classlist` 得到）：
```
+0x110 _hitTestSecurityAnalysis
+0x118 _destinations
+0x120 _hostingChain
+0x128 _touchDetached
```

---

## 3. 卡在哪里（最详细）

### 3.1 一句话

> **触摸事件确实进了 app 进程，但没有变成落在 `PBASimpleLockScreenView` 上的 UITouch，
> 因此 `UIScreenEdgePanGestureRecognizer` 永远到不了 `Ended`，`_handleEdgeSwipe:` 静默返回，页面毫无变化。**

### 3.2 排除清单（都已实测，不是猜测）

| 可能性 | 状态 | 依据 |
|---|---|---|
| 传感器/驱动数据不完整 | ❌ 排除 | 2.1 节修复后数据完整 |
| BackBoard 丢弃事件 | ❌ 排除 | `Missing destination` 0 次 |
| 事件没送到 app | ❌ 排除 | 58 562 次命中 + `clientPort` 解析 + `Sending UIEvent to window: PBASecureWindow` |
| 滑动速度/位移参数不对 | ❌ 排除 | 80/150/300 ms + 短距快扫，含合成与真实手指 |
| 只支持底边（方向问题） | ❌ 排除 | 上/下/左/右四边全部用真实手指试过，无任何反应 |
| UIScene 未激活 | ❌ 排除 | `UISceneActivationStateForegroundActive` |
| PreBoard 崩溃/挂死（页面是残影） | ❌ 排除 | 301 份崩溃报告数量不变；无 `stacks+PreBoard` |
| `shouldBegin` / `shouldReceiveTouch` 闸门 | ❌ 排除 | 前者恒 YES，后者根本没实现 |
| 系统手势判定（`systemGesturesPossible`） | ❌ 排除 | 见 3.3，即使能修也不影响 app 内识别器 |

### 3.3 两条独立的"墙"

**墙 A：系统手势路径（已确认走不通）**

PreBoard 会注册一个 `BKDigitizerTouchStreamClient`，角色是 `system-gestures`：

```
<BKDigitizerTouchStreamClient: 0x…; pid: 213(v25C); PreBoard; system-gestures; creationTime: 106.4975; …>
```

但 BackBoard 只在 `systemGesturesPossible` 为真时才向它复制触摸。而该 flag：

```
= (contact->_hitTestSecurityAnalysis 存在时取到的对象->[+8] == digitizer 事件字段 0x0B001B)
```

`_hitTestSecurityAnalysis` 的类型是 `BKSWindowServerHitTestSecurityAnalysis`，由 CAWindowServer 在命中测试时生成，
其中包含 `_kCAWindowServerHitTestLayerBackground{Bottom,Top,Left,Right}EdgeInset`、背景平均亮度/标准差/
`IsInsecureFiltered`/`DetectedOcclusion` 等数据。

**本移植的 WindowServer 不生成这些数据 → 该对象为空 → flag 恒假 → 触摸从不复制给 app 的 system-gestures 流。**

⇒ 这条路径不是补丁能修的，需要 WindowServer 真正实现层背景统计与边缘内缩计算。

**墙 B：app 内识别器（唯一还可能突破的点）**

`PBASimpleLockScreenView` 上的 `UIScreenEdgePanGestureRecognizer` **不依赖系统手势**，理论上应该能收到触摸。
现在的事实是它收不到 —— 说明 **app 内部的 hit test 没有命中那个视图**（视图 bounds 为 0、或不在窗口的命中链上、
或被其它层遮挡）。

**这一段在 app 进程内部，外部没有任何观测点**：UIKit 的 `touchesBegan/Ended`、
`UIGestureRecognizer state` 这些日志在本 port 中从不输出（格式串存在但运行时不打印）。

### 3.4 为什么不能"直接改 app"绕过

已知最优解法：让 `PreBoard` 在 `viewDidAppear` 里直接调用 `_pushPasscodeView`，**完全绕过触摸**。
补丁早已做好（`PreBoard-patched`，sha256 `6033a855…`），但**改过的 app 二进制无法运行**。

三次实验（原始字节可运行、改 3 条指令卡死、逐指令等价补丁也卡死；后来又试过重算页哈希 + 进 trust cache，仍卡死）。

**但请注意：这个结论尚未被干净地验证过。** 最近一次尝试（`preboard-gate-overlay`）出现的"卡住"，
事后证明是 **backboardd 版本与 boot 镜像 trust cache 不匹配**导致的，与 PreBoard 无关。

已准备好一个修正版 overlay（`pg3-overlay`：等价补丁 PreBoard + 匹配 trust cache 的 backboardd），**但还没测**。
恢复项目时**第一件事就是测它**：

```
sudo bash /mnt/hgfs/hackios/scripts/apfs-apply.sh /mnt/hgfs/hackios/pg3-overlay pg3
```

- 若页面正常出现 ⇒ "改过的 app 不能跑"的结论作废，可直接上 `PreBoard-patched` 解决问题
- 若仍然卡住 ⇒ 才是真的被校验拦截，下一步查 LaunchServices / installd / amfid 三处

### 3.5 已证实不可行的尝试（避免重复）

| 尝试 | 结果 |
|---|---|
| backboardd `0x10000f244` 强制跳转 | 启动挂死（watchdog: `checkin with service: backboardd`） |
| backboardd `0x10000dc70` 强制 flag=true | 无效（该 flag 是比较结果，不是开关） |
| backboardd `0x10000d96c` 比较恒等 | 启动挂死 |
| 触摸侧发布 `displayUUID` + 显示侧发布 `IOMFBUUID` | 与作者文档冲突：内置屏必须 **nil/nil**，发任一测都会导致"零边界" |
| 合成滑动调速度 | 80/150/300 ms 全部无反应（非速度问题） |
| 改 backboardd 日志级别观察 `adding latent:` | 日志级补丁安全可开机，但该分支属"潜在系统手势客户端"路径，普通触摸本就不走 |

### 3.6 外部情况

- 上游 `MC-XiaoXiao/ios_sagit`：**2026-11-04 后停更**，触摸问题至今无解
- `UniXNU/UniXNU-sheng`（小米平板 6S Pro / iPadOS 27，触摸基本可用）：其报告明确写着
  **"Bottom-edge swipes and multi-finger pinches still failed to open App Switcher"**
  ⇒ 底边手势是这类移植的**平台级共同缺陷**

---

## 4. 资产与工具

### 4.1 脚本

| 脚本 | 用途 |
|---|---|
| `scripts/apfs-apply.sh` | **一条命令** plan → validate → apply（validate 失败自动中止） |
| `scripts/apfs-cow.py` | APFS CoW 补丁底层工具 |
| `scripts/usb-storage.py` | 启动 UMS 导出 |
| `scripts/fetch-persist20.py` | 导出最后 20 个 Persist 分片（约 30 MB） |
| `scripts/fetch-all-shards2.py` | 导出全部分片 |
| `scripts/sgp-search.py <dir>` | 搜 `adding latent` / `SGP:` / `systemGesturesPossible` |
| `scripts/missing-dest-search.py` | 搜 BackBoard 丢弃点 `Missing destination` |
| `scripts/decmpfs-generic.py <dir> <out>` | 解压 decmpfs 资源叉压缩文件 |
| `scripts/patch-backboardd*.py` | backboardd 补丁（含页哈希重算） |
| `scripts/pb-methods.py` | PreBoard 类方法表 → IMP 映射 |
| `scripts/pb-find-install.py` | 选择器引用定位（支持 adrp+add / adrp+ldr） |
| `scripts/kc-amfi.py` | 在 kernelcache 里定位 AMFI kext |

### 4.2 分析物（保留）

| 文件 | 内容 |
|---|---|
| `bb_func.txt` | backboardd `0x10000d174` 完整反汇编（1434 行） |
| `bb_pdc.txt` | 同函数伪代码（1310 行） |
| `bbss/` | backboardd 挂死的栈快照（两份） |
| `pb_install.txt` | PreBoard 手势安装点反汇编 |
| `kernelcache.sdm835` | 30.6 MB，含 AMFI/IOHIDFamily 等 kext |
| `iohid_event_types.h` | Apple 开源 IOHIDEvent.h |

### 4.3 Mac 逆向环境（已配好）

- SSH 免密：Windows → `jc@192.168.1.214`（密钥 `~/.ssh/dsh_mac`）
- radare2：`~/r2pkg/Payload/usr/local/bin/r2`
  **必须** `export DYLD_LIBRARY_PATH=$HOME/r2pkg/Payload/usr/local/lib`
- 已上传：`~/backboardd.macho`、`~/PreBoard.macho`

### 4.4 overlay 目录

| 目录 | 内容 |
|---|---|
| `t39-overlay` | **已知可用**基线（原版 PreBoard + SGP backboardd `1eafa814…`） |
| `pg3-overlay` | **待测**：等价补丁 PreBoard `bf63809f…` + 匹配的 backboardd |
| `preboard-gate-overlay` | 旧版（backboardd 不匹配，会卡，勿用） |
| `elem-overlay` | 开机自动 dump 触摸元素树 + 8 秒监听 |
| `sweep-overlay` | 开机自动跑四档速度的合成滑动 |

---

## 5. 恢复项目时的建议顺序

1. **先测 `pg3-overlay`**（唯一还没干净验证的关键前提）——见 3.4
2. 若改过的 app 能跑 → 直接用 `PreBoard-patched` 调 `_pushPasscodeView`，触摸问题即被绕过
3. 若不能跑 → 查 LaunchServices / installd / amfid 三处，找出真正的拦截点
4. 若要走正规路线修触摸 → 需要实现 WindowServer 的层背景统计（墙 A），工作量大
