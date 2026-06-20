# kg-doorbell
基于 Camera2 API + TCP 局域网的智能门铃应用，支持运动检测、跨设备响铃推送、消息通知和锁屏悬浮窗。

# 下载链接以及源代码：
123云盘（包含源代码和软件）：https://1823501963.share.123865.com/123pan/jE4Fjv-VTMih
蓝奏云下载（不含源代码）：https://wwbpg.lanzouu.com/iuk953sfbzad
密码:2bbo

# 智能门铃 Android 应用

基于 Camera2 API + TCP 局域网的智能门铃应用，支持运动检测、跨设备响铃推送、消息通知和锁屏悬浮窗。

## 功能特性

### 摄像头监控
- Camera2 API 驱动，后台持续帧采集
- YUV luminance 帧差分析驱动运动检测
- 三档灵敏度配置（高/中/低）
- 响铃时长可自定义（1-60 秒）
- 检测后 3 秒冷却期，防止重复触发

### 跨设备联动
- 内置 TCP 服务器（端口 45231），局域网内设备自动发现
- 支持通过 IP 地址或设备 ID 发送响铃指令
- 支持自定义消息推送
- 自动网络扫描发现同局域网门铃设备
- 3 次重试机制，500ms 间隔，5 秒超时
- 区分"连接超时"、"连接被拒绝"、"协议错误"三种失败情况

### 锁屏悬浮窗
- 检测到运动时弹出悬浮窗，自动亮屏
- 5 秒后自动隐藏
- 支持"检测到有人"和"有人按门铃"两种场景
- 悬浮窗内容更新（连续触发时刷新文本）

### 后台保活机制
- AlarmManager 定时唤醒（每分钟一次）
- 前台服务（ForegroundService）确保后台运行
- 监听系统事件（BOOT_COMPLETED、屏幕亮起、网络变化、充电等）
- PARTIAL_WAKE_LOCK 保持 CPU 运行
- Service 被杀后自动重启恢复

### 权限管理
- Android 7-14 全版本兼容
- 支持 CAMERA、INTERNET、FOREGROUND_SERVICE、SYSTEM_ALERT_WINDOW 等权限
- 悬浮窗权限检查与引导

## 技术架构

```
├── DoorbellService.java          # 核心服务：摄像头、运动检测、TCP服务器协调
├── ServiceMotionDetector.java     # YUV帧差运动检测（独立于Fragment生命周期）
├── DoorbellServer.java           # TCP服务器（端口45231）
├── ClientHandler.java             # TCP连接处理：RING/MSG/SCAN命令
├── OverlayManager.java            # 锁屏悬浮窗管理
├── KeepAliveReceiver.java         # 系统事件广播接收器
├── KeepAliveAlarm.java            # AlarmManager定时唤醒
├── CameraFragment.java            # 摄像头监控页面
├── ConnectFragment.java          # 跨设备联动页面（扫描/发送）
├── SettingsFragment.java          # 设置页面
└── DeviceChecker / MsgSender / NetworkScanner  # TCP通信模块
```

### 关键设计决策

**1. Service 独立于 Activity 生命周期**
摄像头和运动检测运行在 `DoorbellService` 中，不依赖 Activity。Fragment 切换、Activity 销毁不影响监控。

**2. 运动检测状态持久化**
响铃阻塞状态（`motion_ring_block_ms`）通过 SharedPreferences 持久化，Service 重启后能读到"刚响过铃"，防止重复响铃。

**3. 本机 IP 过滤**
发送端自动获取所有本机 IP（包含 127.0.0.1 和多网卡情况），发送前过滤目标列表，防止自己响自己。

**4. 悬浮窗同步**
远程响铃时，悬浮窗通过 `OnCompletionListener` 与铃声同步隐藏，不依赖独立定时器。

## 权限说明

| 权限 | 用途 |
|------|------|
| CAMERA | 摄像头帧采集 |
| INTERNET | TCP 通信 |
| FOREGROUND_SERVICE | 后台运行 |
| FOREGROUND_SERVICE_CAMERA | 前台服务类型 |
| SYSTEM_ALERT_WINDOW | 悬浮窗 |
| RECEIVE_BOOT_COMPLETED | 开机自启 |
| WAKE_LOCK | CPU 保活 |
| SCHEDULE_EXACT_ALARM | 精确闹钟 |
| POST_NOTIFICATIONS | 通知权限（Android 13+） |
| READ_EXTERNAL_STORAGE | 读取自定义铃声 |

## 编译构建

```bash
# 使用项目提供的构建脚本
cd java
./build3.bat    # Windows

# 输出 APK
java/build/doorbell.apk
```

### 签名配置
- 使用 debug.keystore 签名
- 支持 v1+v2 双签名（兼容小米等设备）
- minSdkVersion: 24 (Android 7.0)
- targetSdkVersion: 34 (Android 14)

## 版本历史

### v1.1（最新）
- 修复：Service 重启后重复响铃（状态持久化）
- 修复：关闭开关后保活闹钟仍触发
- 修复：远程响铃不弹悬浮窗
- 修复：发送者自己也响铃（本机 IP 过滤）
- 修复：Android 7 消息通知不显示
- 优化：悬浮窗内容连续刷新
- 优化：SharedPreferences 读取缓存

### v1.0
- 基础功能上线：摄像头监控、跨设备联动、悬浮窗

## 项目结构

```
Android/
├── java/
│   ├── src/com/doorbell/app/     # 源代码
│   ├── res/                      # 资源文件（布局、图标、字符串）
│   ├── build/                    # 构建产物
│   ├── build.bat / build3.bat    # 构建脚本
│   └── AndroidManifest.xml
└── android-sdk/                   # Android SDK
```

## 开发备注

### D8/R8 兼容性
项目使用 D8 编译器（而非 R8）进行 DEX 编译。避免在关键路径使用匿名内部类（如 `Runnable`、`OnClickListener`），以防止 D8 出现 `NullPointerException`。所有异步回调均使用独立命名类。

### 本机 IP 获取
使用 `NetworkInterface.getNetworkInterfaces()` 遍历所有网络接口，获取所有 IPv4 地址用于可靠过滤。

### 悬浮窗版本适配
- Android 8+ (API 26+)：使用 `TYPE_APPLICATION_OVERLAY`
- Android 7 (API 24-25)：使用 `TYPE_PHONE`
