# HackiOS · 小米 6（sagit）

在 **小米 6（msm8998 / SDM835）** 上引导原厂 **iPadOS 18.7.10（22H374，arm64）**。

当前状态：**能开机进入 PreBoard 的"上滑升级"页，触摸无法触发任何操作。**

---

## 一、刷入方式

全程使用 `fastboot boot` 直接引导，**不写任何分区**，不会把手机刷坏。

### 准备

| 项目 | 说明 |
|---|---|
| 电脑 | Ubuntu（示例路径 `/mnt/hgfs/hackios`） |
| 手机 | 已解锁 bootloader，能进 fastboot |
| 文件 | `boot-sagit-edk2.img`（UMS 引导）、`LinuxSimpleMassStorage.efi`、`scripts/`、`build/apfs/apfs-image` |

### 四步

**1. 进 UMS**——把手机 APFS 分区当 U 盘暴露给电脑

```bash
sudo fastboot boot boot-sagit-edk2.img
```

**2. 启动导出**——出现 `exporter_ready: true` / `success: true` 即成功

```bash
sudo python3 /mnt/hgfs/hackios/scripts/usb-storage.py start --no-uart --device /dev/sdg --payload /mnt/hgfs/hackios/LinuxSimpleMassStorage.efi
```

`--device` 的值用 `lsblk` 确认（手机暴露出来的那个盘，通常是 `/dev/sdg`，但也可能是 `sdf`/`sdh`）。

**3. 应用补丁**——一条命令完成 plan → validate → apply（validate 失败会自动中止，不会写坏分区）

```bash
sudo bash /mnt/hgfs/hackios/scripts/apfs-apply.sh /mnt/hgfs/hackios/<overlay目录> <标签>
```

**4. 引导系统**

```bash
sudo fastboot boot boot-sagit-<版本>.img
```

### 三个必须注意的坑

1. **trust cache 必须匹配**
   写进系统卷的守护进程，其 cdhash 必须在当前 boot 镜像的 trust cache 里。不匹配时该进程起不来、**整机卡死**（`backboardd` 尤其致命，表现为 `checkin with service: backboardd` 失败）。
2. **overlay 必须一次 apply 到底**
   plan / validate / apply 要在同一次 UMS 会话内完成。中途开机后 APFS 块布局变化，旧 delta 会报 `source structure changed at block 0`。
3. **不要改动 `backboardd` 的启动路径**
   函数 `0x10000d174` 在启动期也会执行，任何改动都会破坏初始化（已实测三次，全部挂死）。

### 自行构建

- 仓库分支：`codex/sagit-t-routing-sample`
- 工作流：`.github/workflows/build-sagit-boot.yml`（约 35 分钟）
- 产物：`boot-sagit`（镜像）、`input-client`（`inputctl` 诊断工具）、`kernelcache`
- 自定义二进制放在 `firmware/preboard/<名字>`，并在工作流 `--trust-file` 列表登记

---

## 二、已经解决了什么

### 1. 触摸驱动碎片化（真实修复）

**问题**：原驱动把传感器空帧直接当作抬起，一次物理滑动被切成多段短促触点，边缘识别器永远看不到"从底边起笔 + 足够位移"。

**修复**：`drivers/input/SynapticsTouch` 增加 100 ms 空帧时间宽限——空帧不再透传为抬起，而是桥接为持续接触。

**实测**：一次滑动 = 一次接触 = 从 `y=1.0000` 连续到 `y≈0.0`，300–1600 ms，单次 down/up。

| 计数 | 修复前 | 修复后 |
|---|---|---|
| `TouchInputReports` | 16 | 6243 |
| `TouchDown` | 0 | 67 |
| `TouchUp` | 0 | 67 |
| `TouchBridgedFrames` | 0 | 523 |

### 2. 系统卷补丁能力

- **可替换 decmpfs 压缩文件**：改造 `tools/apfs-image`，支持替换带 `com.apple.ResourceFork` 的压缩文件（删 `com.apple.decmpfs` xattr、清 inode 压缩标志、保留 ResourceFork），并通过 `apfsck` 校验
- **本地解压 decmpfs**：按块扫描 zlib 流解出 `PreboardService`(74,432 B)、`datamigrator`(255,360 B)、`backboardd`(1,260,544 B)
- **重算 CodeDirectory 页哈希**：保留 identifier / requirements / entitlements，只重算 `nCode` 页的 sha256，让修改后的二进制签名自洽
- **一条命令 apply**：`scripts/apfs-apply.sh`

### 3. 触摸投递链路已逐层验证（全部正常）

| 层 | 证据 |
|---|---|
| 传感器 → 驱动 | RMI4 读数正常，连续触点完整 |
| 驱动 → IOHIDEventDriver | `collectionDispatch=1`，事件树完整 |
| BackBoard 服务匹配 | `Built-In=1`、`DisplayIntegrated=1`、`DigitizerCollectionDispatch=1` |
| BackBoard 命中测试 | **58 562 条** `hitTest` 记录，全部解析出 `contextID` + `clientPort` |
| BackBoard → app | **0 条** `Missing destination for hit tested context`（从未丢弃） |
| 合成滑动 | `status=0x0 released=1 delivery_verified=1`（80/150/300 ms 全通） |
| UIScene 状态 | `activationState: UISceneActivationStateForegroundActive` |
| app 存活 | 崩溃报告 301 份长期不变，**无 `stacks+PreBoard`** |

### 4. PreBoard 手势链已完整逆向

```
UIScreenEdgePanGestureRecognizer   action=@selector(_handleEdgeSwipe:)   setEdges: 4
  └─ _handleEdgeSwipe:  @ 0x100001eb0
       cmp recognizer.state, #3 (Ended)
       b.ne → 直接 return
       tail-call objc_msgSend(self, "_pushPasscodeView")

UITapGestureRecognizer            action=@selector(_handleHomeButtonPressed:)   taps=1
```

- `gestureRecognizerShouldBegin:` @ `0x100002ae0` = `mov w0,#1; ret` —— **无条件允许**
- **没有任何类实现** `shouldReceiveTouch:` / `shouldReceiveEvent:` —— 这两道闸门不存在
- 识别器挂在 `PBASimpleLockScreenView`（类对象 `0x1000250b8`），`initWithFrame:CGRectZero` 创建
- 目标动作 `_pushPasscodeView`（selref `0x1000237b8` → `0x10001267c`）

### 5. BackBoard 的系统手势判定已摸清

`systemGesturesPossible` 位于 `0x10000d174`（3800 字节，引用 `BKSHIDEventDigitizerPathAttributes` / `BKSHIDEventDigitizerAttributes` / `BKSHIDEventDeferringToken`）：

```c
x8 = contact->_hitTestSecurityAnalysis;          // BKTouchContact +0x110
if (x8) { x0 = msgSend(contact->_hostingChain /* +0x120 */); x0 = claimAutoreleased(); }
w8 = x0 ? [x0 + 8] : 0;
w9 = arg3->field8;                                // IOHIDEventGetIntegerValue(event, 0x0B001B)
w21 = (w8 == w9);                                 // → systemGesturesPossible
```

`BKTouchContact` 的 ivar 布局：

```
+0x110  _hitTestSecurityAnalysis
+0x118  _destinations
+0x120  _hostingChain
+0x128  _touchDetached
```

---

## 三、卡在哪里

### 一句话

**触摸事件确实进了 app 进程，但没有变成落在 `PBASimpleLockScreenView` 上的 UITouch；`UIScreenEdgePanGestureRecognizer` 因此永远到不了 `Ended`，`_handleEdgeSwipe:` 静默返回，页面毫无变化。**

### 已排除的可能（全部有实测依据）

| 可能原因 | 结论 | 依据 |
|---|---|---|
| 传感器 / 驱动数据不完整 | 排除 | 修复后数据完整（见 2.1） |
| BackBoard 丢弃事件 | 排除 | `Missing destination` 0 次 |
| 事件没送到 app | 排除 | 58 562 次命中 + `clientPort` 解析 + `Sending UIEvent to window: PBASecureWindow` |
| 滑动速度 / 位移参数不对 | 排除 | 80 / 150 / 300 ms + 短距快扫，合成与真实手指都试过 |
| 只支持某一方向（方向搞错） | 排除 | 上 / 下 / 左 / 右四条边均用真实手指试过，无任何反应 |
| UIScene 未激活 | 排除 | `UISceneActivationStateForegroundActive` |
| PreBoard 崩溃 / 挂死（页面是残影） | 排除 | 301 份崩溃报告数量不变；无 `stacks+PreBoard` |
| `shouldBegin` / `shouldReceiveTouch` 闸门 | 排除 | 前者恒 YES，后者根本没实现 |
| 系统手势判定 `systemGesturesPossible` | 排除 | 见下，即使修好也不影响 app 内识别器 |

### 两堵独立的墙

#### 墙 A：系统手势路径（已确认走不通）

PreBoard 会注册一个 `system-gestures` 角色的触摸流客户端：

```
<BKDigitizerTouchStreamClient: 0x…; pid: 213(v25C); PreBoard; system-gestures; creationTime: 106.4975; …>
```

但 BackBoard 只在 `systemGesturesPossible` 为真时才向它复制触摸，而该标志要求 `contact->_hitTestSecurityAnalysis` 存在。这个对象的类型是 `BKSWindowServerHitTestSecurityAnalysis`，由 **CAWindowServer 在命中测试时生成**，其中包含：

```
_kCAWindowServerHitTestLayerBackgroundBottomEdgeInset
_kCAWindowServerHitTestLayerBackgroundTopEdgeInset
_kCAWindowServerHitTestLayerBackgroundLeftEdgeInset
_kCAWindowServerHitTestLayerBackgroundRightEdgeInset
_kCAWindowServerHitTestLayerBackgroundAverageContrastThreshold
_kCAWindowServerHitTestLayerBackgroundStandardDeviation
```

**本移植的 WindowServer 不生成这些数据 → 对象为空 → 标志恒假 → 触摸从不复制给 app 的 system-gestures 流。**

⇒ 这条路径不是打补丁能解决的，需要 WindowServer 真正实现每层的背景统计与边缘内缩计算。

#### 墙 B：app 内识别器（唯一还可能突破的点）

`PBASimpleLockScreenView` 上的 `UIScreenEdgePanGestureRecognizer` **不依赖系统手势**，理论上应该能收到触摸。现在它收不到，说明 **app 内部的 hit test 没有命中该视图**（bounds 为 0 / 不在命中链上 / 被其它层遮挡）。

问题在于：**这一段完全在 app 进程内部，外部没有任何观测点**——UIKit 的 `touchesBegan/Ended`、`UIGestureRecognizer state` 这些日志在本移植中从不输出（格式串存在，运行时 0 命中）。

### 为什么不能直接改 app 绕过

最优解法本应是：让 `PreBoard` 在 `viewDidAppear` 里直接调用 `_pushPasscodeView`，**完全绕过触摸**。补丁已经做好（`6033a855…`），但**改过的 app 二进制无法运行**。

三次实验：原始字节可运行、改 3 条指令卡死、逐指令等价补丁也卡死；后来又试过重算页哈希 + 进 trust cache，仍然卡死。

> ⚠️ **但这个结论尚未被干净地验证过。** 最近一次尝试出现的"卡住"，事后证明是 **backboardd 版本与 boot 镜像 trust cache 不匹配**导致的，与 PreBoard 无关。修正版 overlay（等价补丁 PreBoard + 匹配的 backboardd）已备好但**还没测**——恢复项目时第一件事就是测它：
>
> - 若页面正常出现 ⇒ "改过的 app 不能跑"作废，可直接上 `PreBoard-patched` 解决问题
> - 若仍然卡住 ⇒ 才是真的被校验拦截，下一步查 LaunchServices / installd / amfid 三处

### 已证实不可行的尝试

| 尝试 | 结果 |
|---|---|
| backboardd `0x10000f244` 强制跳转 | 启动挂死（`checkin with service: backboardd`） |
| backboardd `0x10000dc70` 强制 flag = true | 无效（该 flag 是比较结果，不是开关） |
| backboardd `0x10000d96c` 比较恒等 | 启动挂死 |
| 触摸侧发 `displayUUID` + 显示侧发 `IOMFBUUID` | 与作者文档冲突：内置屏必须 **nil/nil**，发任一侧都会造成"零边界" |
| 合成滑动调速度 | 80 / 150 / 300 ms 全无反应（非速度问题） |
| 改 backboardd 日志级别观察 `adding latent:` | 可安全开机，但该分支只服务"潜在系统手势客户端"，普通触摸本就不走 |

### 外部情况

- 上游 `MC-XiaoXiao/ios_sagit`：**2026-11-04 后停更**，触摸问题至今无解
- `UniXNU/UniXNU-sheng`（小米平板 6S Pro / iPadOS 27，触摸基本可用）：报告中明确写着
  **"Bottom-edge swipes and multi-finger pinches still failed to open App Switcher"**
  ⇒ 底边手势是这类移植的**平台级共同缺陷**

---

## 四、工具

| 脚本 | 用途 |
|---|---|
| `scripts/apfs-apply.sh` | 一条命令 plan → validate → apply（失败即中止） |
| `scripts/apfs-cow.py` | APFS CoW 补丁底层工具 |
| `scripts/usb-storage.py` | 启动 UMS 导出 |
| `scripts/fetch-persist20.py` | 导出最后 20 个 Persist 分片（约 30 MB） |
| `scripts/sgp-search.py <dir>` | 搜 `adding latent` / `SGP:` / `systemGesturesPossible` |
| `scripts/missing-dest-search.py` | 搜 BackBoard 丢弃点 `Missing destination` |
| `scripts/decmpfs-generic.py <dir> <out>` | 解压 decmpfs 资源叉压缩文件 |
| `scripts/patch-backboardd*.py` | backboardd 补丁（含页哈希重算） |
| `scripts/pb-methods.py` | PreBoard 类方法表 → IMP 映射 |
| `tools/inputctl` | 设备端诊断：`tap` / `hid-tap` / `hid-swipe` / `monitor` |

---

## 五、恢复项目时的顺序

1. **先测修正版 overlay**——唯一还没干净验证的关键前提（见 3.4）
2. 若改过的 app 能跑 → 直接用 `PreBoard-patched` 调 `_pushPasscodeView`，触摸问题即被绕过
3. 若不能跑 → 查 LaunchServices / installd / amfid，找出真正的拦截点
4. 若要走正规路线修触摸 → 需要实现 WindowServer 的层背景统计（墙 A），工作量大

---

## 六、2026-12 补充（镜像对比与打包配置）

### 6.1 别人发布的镜像为什么在本机黑屏重启

拿到的第三方 `boot-sagit.img` 与我们的镜像有三处差异：

1. **boot-uuid 写死**：`boot-args` 里 `boot-uuid=7C32662E-…`，是本机以外的 APFS 卷 UUID。
   改成自己机器的 UUID（`boot-uuid=584B947F-…`）才能引导。替换方法：
   EFI payload 里该字符串出现 3 次，等长替换即可。
2. **boot-args 差异**：`debug=0x14a`（对方）vs `debug=0x14e`（我们），差 `0x4`（`DB_KDB`），与触摸无关。
3. **kernelcache 多 17 个 kext**（77 vs 60），含 `AppleSEPManager`、`AppleSEPKeyStore`、`IOPCIFamily`、
   `IOGPUFamily`、`hfs`、`QuartzCore.displayable` 等。**本机没有 SEP**，SEP 相关 kext 启动即崩，
   表现为黑屏后自动重启。

### 6.2 镜像结构（便于自行拆解）

`boot-sagit.img` 是标准 Android v0 boot 镜像：

```
kernel  = gzip 压缩的 EDK2
ramdisk = MI6BOOT1 容器 + 裸 LZMA1 流（内含 XnuBridge.efi）
```

`MI6BOOT1` 头部：`<8sIIIIQQII16s` = magic / version / size / flags / delay / stored / expanded / crc(stored) / crc(expanded) / reserved

**注意**：`lzma.decompress(..., format=FORMAT_ALONE)` 会报 `Corrupt input data`，
必须用 `FORMAT_RAW` + 显式 filters（dict_size 8 MiB、lc3 lp0 pb2），并跳过前 13 字节头部：

```python
filters = [{"id": lzma.FILTER_LZMA1, "dict_size": 8<<20, "lc":3, "lp":0, "pb":2}]
efi = lzma.LZMADecompressor(format=lzma.FORMAT_RAW, filters=filters).decompress(body[13:])
```

重新打包用 `scripts/mi6_boot.py` 的 `pack_payload()` + `assemble()`（会重算 ramdisk 长度与头部 SHA1）。

### 6.3 缺失的驱动只是没写进打包列表

对比发现对方 kernelcache 里的 `org.darwin.driver.*` 有 10 个我们没有。查证后：

**这些驱动源码全在本仓库中**，只是 `drivers/Build.json` 的 `display-runtime.roots` 没列它们。
补齐以下条目即可（已提交 `4786fcd82bcb`）：

```json
"org.darwin.driver.QcomPMIC",
"org.darwin.driver.QcomRPM",
"org.darwin.driver.QcomSCM",
"org.darwin.driver.QcomButtons",
"org.darwin.driver.FingerprintHID",
"org.darwin.driver.PMI8998WLED",
```

补齐后构建验证：**背光由 `PMI8998WLED` 负责**（之前一直不亮就是缺它），
`FingerprintHID` 提供 Home 键诊断通道，`QcomButtons` 提供电源/音量键。

### 6.4 Home 键合成通道（绕开触摸的一条路）

`FingerprintHID` 实现了诊断属性：

```
写  HIDDiagnosticInputEnabled = true    // 先开闸门（否则 diagnosticPulse 不执行）
写  HIDDiagnosticPulse = true           // 触发一次 Home 按下+抬起
读  HIDDiagnosticLastReleased           // 自动释放完成
读  HIDDiagnosticPulses / HomeInputReports / HomeLastDown   // 计数校验
```

`inputctl home-pulse`（提交 `83a743fce40f`）封装了上述流程。

**时序很重要**：PreBoard 的触摸流在启动约 106 秒后才创建，脉冲若发得太早（我们第一次用的是
rc 启动后 15–90 秒）全部落在 PreBoard 尚未运行的时间窗内，表现为"毫无反应"。
可用窗口是启动后 95 秒起。
