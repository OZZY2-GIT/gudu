# 小智 ESP32 项目架构文档

## 1. 项目概述

小智 ESP32 是一个基于 ESP32 芯片的智能语音交互设备，支持离线语音唤醒、实时语音识别、大语言模型对话和语音合成。项目采用模块化设计，支持多种硬件平台，通过 MCP（Model Context Protocol）协议实现设备控制和能力扩展。

### 1.1 核心特性

- **语音交互**：支持离线唤醒词检测、实时语音识别（ASR）、文本转语音（TTS）
- **网络通信**：支持 WebSocket 和 MQTT+UDP 两种通信协议
- **设备控制**：通过 MCP 协议实现设备能力发现和控制
- **多硬件支持**：支持 70+ 种开源硬件平台
- **OTA 升级**：支持固件和资源文件的远程升级
- **多语言支持**：支持中文、英文、日文等多种语言

## 2. 项目目录结构

```
xiaozhi-esp32/
├── main/                    # 主程序代码
│   ├── application.cc/h     # 应用主逻辑，设备状态管理
│   ├── main.cc             # 程序入口
│   ├── protocols/          # 网络协议实现
│   │   ├── protocol.h      # 协议基类
│   │   ├── mqtt_protocol.cc/h  # MQTT+UDP 协议实现
│   │   └── websocket_protocol.cc/h  # WebSocket 协议实现
│   ├── audio/              # 音频处理模块
│   │   ├── audio_service.cc/h  # 音频服务主类
│   │   ├── audio_codec.h   # 音频编解码器接口
│   │   ├── codecs/         # 各种音频编解码器实现
│   │   ├── processors/     # 音频处理器（AEC、降噪等）
│   │   └── wake_words/     # 唤醒词检测实现
│   ├── display/            # 显示模块
│   ├── boards/             # 硬件板级支持
│   ├── mcp_server.cc/h     # MCP 协议服务器实现
│   ├── ota.cc/h            # OTA 升级模块
│   └── assets/             # 资源文件（音频、字体等）
├── docs/                   # 文档目录
├── partitions/             # 分区表配置
└── managed_components/     # ESP-IDF 组件依赖
```

## 3. 系统架构设计

### 3.1 整体架构图

```
┌─────────────────────────────────────────────────────────┐
│                    Application Layer                     │
│  (设备状态管理、事件循环、用户交互控制)                    │
└──────────────────┬──────────────────────────────────────┘
                   │
        ┌──────────┴──────────┐
        │                     │
┌───────▼────────┐   ┌────────▼────────┐
│  Protocol      │   │  Audio Service  │
│  (网络通信)    │   │  (音频处理)      │
└───────┬────────┘   └────────┬────────┘
        │                     │
┌───────▼────────┐   ┌────────▼────────┐
│  Network       │   │  Audio Codec    │
│  (WiFi/4G)     │   │  (编解码)        │
└────────────────┘   └─────────────────┘
        │                     │
┌───────▼────────────────────▼────────┐
│            Board Layer               │
│  (硬件抽象层：显示、音频、网络、GPIO)  │
└─────────────────────────────────────┘
```

### 3.2 核心模块说明

#### 3.2.1 Application 模块

`Application` 类是系统的核心控制器，负责：

- **设备状态管理**：维护设备的各种状态（空闲、连接中、监听、说话等）
- **事件循环**：处理各种异步事件（音频数据、唤醒词、网络事件等）
- **协议协调**：协调网络协议和音频服务的交互
- **用户交互**：处理用户输入（按键、唤醒词等）

**关键设计**：
- 使用 FreeRTOS 事件组（EventGroup）实现事件驱动
- 使用 `Schedule()` 方法确保线程安全的任务调度
- 单例模式，全局唯一实例

#### 3.2.2 Protocol 模块

协议层提供统一的网络通信接口，支持两种实现：

1. **WebSocketProtocol**：基于 WebSocket 的全双工通信
   - 文本消息：JSON 格式的控制消息
   - 二进制消息：Opus 编码的音频数据
   - 支持多种二进制协议版本（v1/v2/v3）

2. **MqttProtocol**：MQTT + UDP 混合协议
   - MQTT：控制消息和状态同步
   - UDP：实时音频数据传输（AES 加密）

**关键设计**：
- 策略模式：通过基类 `Protocol` 定义统一接口
- 回调机制：通过回调函数处理异步事件
- 会话管理：通过 `session_id` 管理对话会话

#### 3.2.3 Audio Service 模块

音频服务负责音频数据的采集、处理和编解码：

**数据流**：
```
麦克风 → [音频处理器] → 编码队列 → [Opus编码器] → 发送队列 → 服务器
服务器 → 解码队列 → [Opus解码器] → 播放队列 → 扬声器
```

**关键组件**：
- **AudioProcessor**：音频预处理（AEC、降噪、VAD）
- **WakeWord**：唤醒词检测（支持 ESP-SR 和 AFE）
- **OpusEncoder/Decoder**：音频编解码
- **OpusResampler**：采样率转换

**任务设计**：
- `AudioInputTask`：音频采集和处理
- `AudioOutputTask`：音频播放
- `OpusCodecTask`：音频编解码

#### 3.2.4 MCP Server 模块

MCP（Model Context Protocol）服务器实现设备能力的标准化接口：

**功能**：
- **工具注册**：注册设备控制工具（音量、亮度、拍照等）
- **能力发现**：服务器可以查询设备支持的工具列表
- **工具调用**：服务器通过 JSON-RPC 2.0 调用设备工具
- **用户工具**：区分 AI 可见工具和用户专用工具

**工具类型**：
- **Common Tools**：AI 可见的常用工具（音量、亮度等）
- **User Only Tools**：仅用户可见的工具（系统信息、重启等）

## 4. 设备状态机

### 4.1 状态定义

```cpp
enum DeviceState {
    kDeviceStateUnknown,        // 未知状态
    kDeviceStateStarting,        // 启动中
    kDeviceStateConfiguring,     // 配置中（WiFi配置）
    kDeviceStateIdle,            // 空闲
    kDeviceStateConnecting,      // 连接服务器中
    kDeviceStateListening,        // 监听中（录音）
    kDeviceStateSpeaking,         // 说话中（播放TTS）
    kDeviceStateUpgrading,        // 升级中
    kDeviceStateActivating,       // 激活中
    kDeviceStateAudioTesting,     // 音频测试中
    kDeviceStateFatalError        // 致命错误
};
```

### 4.2 状态转换图

```
[启动] → Starting → [网络就绪] → Activating → [激活完成] → Idle
                                                      ↓
                                              [用户唤醒/按键]
                                                      ↓
                                              Connecting → [连接成功] → Listening
                                                      ↓
                                              [收到TTS] → Speaking → [TTS结束] → Listening/Idle
                                                      ↓
                                              [检测到新版本] → Upgrading → [升级完成] → 重启
```

### 4.3 状态转换逻辑

状态转换由 `Application::SetDeviceState()` 方法统一管理：

1. **状态验证**：检查状态转换的合法性
2. **事件通知**：发送状态变化事件
3. **硬件控制**：根据状态控制硬件（LED、显示屏等）
4. **服务控制**：启用/禁用相关服务（音频处理、唤醒词检测等）

## 5. 事件驱动机制

### 5.1 事件类型

系统使用 FreeRTOS 事件组管理事件：

```cpp
#define MAIN_EVENT_SCHEDULE          (1 << 0)  // 任务调度
#define MAIN_EVENT_SEND_AUDIO       (1 << 1)  // 发送音频数据
#define MAIN_EVENT_WAKE_WORD_DETECTED (1 << 2)  // 唤醒词检测
#define MAIN_EVENT_VAD_CHANGE       (1 << 3)  // 语音活动检测变化
#define MAIN_EVENT_ERROR            (1 << 4)  // 网络错误
#define MAIN_EVENT_CHECK_NEW_VERSION_DONE (1 << 5)  // 版本检查完成
#define MAIN_EVENT_CLOCK_TICK       (1 << 6)  // 时钟 tick
```

### 5.2 事件循环

主事件循环在 `Application::MainEventLoop()` 中实现：

```cpp
void Application::MainEventLoop() {
    while (true) {
        // 等待事件
        auto bits = xEventGroupWaitBits(event_group_, 
            MAIN_EVENT_SCHEDULE | MAIN_EVENT_SEND_AUDIO | ...,
            pdTRUE, pdFALSE, portMAX_DELAY);
        
        // 处理各种事件
        if (bits & MAIN_EVENT_SEND_AUDIO) {
            // 发送音频数据到服务器
        }
        if (bits & MAIN_EVENT_WAKE_WORD_DETECTED) {
            // 处理唤醒词
        }
        // ...
    }
}
```

### 5.3 线程安全的任务调度

使用 `Schedule()` 方法实现跨线程任务调度：

```cpp
void Application::Schedule(std::function<void()> callback) {
    {
        std::lock_guard<std::mutex> lock(mutex_);
        main_tasks_.push_back(std::move(callback));
    }
    xEventGroupSetBits(event_group_, MAIN_EVENT_SCHEDULE);
}
```

这确保了所有对协议和状态的访问都在主事件循环线程中进行，避免了竞态条件。

## 6. 硬件抽象层（Board Layer）

### 6.1 Board 接口

`Board` 类提供硬件抽象接口：

- **GetDisplay()**：获取显示屏对象
- **GetAudioCodec()**：获取音频编解码器
- **GetNetwork()**：获取网络接口（WiFi/4G）
- **GetLed()**：获取 LED 控制对象
- **GetCamera()**：获取摄像头对象（可选）

### 6.2 板级支持

每个硬件平台通过实现 `Board` 接口来适配：

- **boards/common/**：通用板级支持代码
- **boards/bread-compact-wifi-lcd/**：特定板级实现

### 6.3 配置系统

通过 `Kconfig` 系统进行编译时配置：

- 音频编解码器选择
- 显示屏类型选择
- 网络接口选择（WiFi/4G）
- 功能开关（AEC、唤醒词类型等）

## 7. 数据流设计

### 7.1 音频数据流

**上行（设备→服务器）**：
```
麦克风采集 → PCM数据 → [音频处理器] → PCM数据 → 
[Opus编码] → 编码包 → [网络协议] → 服务器
```

**下行（服务器→设备）**：
```
服务器 → [网络协议] → 编码包 → [Opus解码] → 
PCM数据 → [重采样] → PCM数据 → 扬声器播放
```

### 7.2 控制消息流

**设备→服务器**：
```
用户操作/状态变化 → Application → Protocol → 
JSON消息 → 网络传输 → 服务器
```

**服务器→设备**：
```
服务器 → 网络传输 → JSON消息 → Protocol回调 → 
Application处理 → 状态更新/硬件控制
```

## 8. 内存管理

### 8.1 队列管理

- **音频队列**：使用 `std::deque` 管理音频数据包
- **任务队列**：使用 `std::deque` 管理异步任务
- **队列大小限制**：防止内存溢出

### 8.2 智能指针

- 使用 `std::unique_ptr` 管理音频数据包
- 使用 `std::unique_ptr` 管理协议对象
- 自动内存释放，避免内存泄漏

### 8.3 内存优化

- 音频数据包复用
- 及时释放不需要的资源
- 使用堆内存分配大块数据

## 9. 错误处理机制

### 9.1 网络错误

- **连接失败**：自动重试，显示错误提示
- **超时处理**：检测连接超时，自动断开
- **错误回调**：通过 `OnNetworkError` 回调通知应用层

### 9.2 音频错误

- **编解码失败**：记录日志，跳过当前帧
- **队列溢出**：丢弃旧数据，保护新数据
- **硬件错误**：进入错误状态，提示用户

### 9.3 状态恢复

- 网络断开后自动重连
- 音频服务异常后重启
- 固件升级失败后回退

## 10. 性能优化

### 10.1 音频处理优化

- **多任务并行**：采集、处理、编解码分离
- **队列缓冲**：减少实时性要求
- **采样率适配**：根据需求选择合适的采样率

### 10.2 网络优化

- **UDP 传输**：音频数据使用 UDP 降低延迟
- **数据压缩**：Opus 编码减少带宽占用
- **连接复用**：保持长连接，减少握手开销

### 10.3 功耗优化

- **电源管理**：空闲时降低功耗
- **任务调度**：合理设置任务优先级
- **硬件休眠**：未使用时关闭硬件模块

## 11. 扩展性设计

### 11.1 协议扩展

- 通过 `Protocol` 基类可以轻松添加新协议
- 统一的接口设计，便于切换协议

### 11.2 硬件扩展

- 通过 `Board` 接口可以支持新硬件
- 模块化设计，便于添加新功能

### 11.3 功能扩展

- MCP 工具系统支持动态添加功能
- 回调机制支持功能扩展
- 配置系统支持功能开关

## 12. 总结

小智 ESP32 项目采用分层架构设计，通过清晰的模块划分和接口定义，实现了：

- **高内聚低耦合**：各模块职责明确，接口清晰
- **可扩展性强**：易于添加新功能和硬件支持
- **可维护性好**：代码结构清晰，文档完善
- **性能优化**：多任务并行，资源合理利用

这种架构设计使得项目能够支持多种硬件平台，适应不同的应用场景，同时保持代码的可维护性和可扩展性。

