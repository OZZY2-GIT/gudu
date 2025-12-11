# 软串口快速使用指南

## ⚠️ 重要提醒

**当前配置使用的 GPIO10 和 GPIO11 通常连接到 ESP32 的 Flash 存储器！**

强烈建议修改为其他可用引脚，否则可能导致：
- 无法启动
- 启动失败
- 系统崩溃

## 快速修改引脚

编辑 `main/main.cc` 文件，修改以下行：

```c
// 原配置（不推荐）
#define SOFT_UART_TX_PIN GPIO_NUM_10  
#define SOFT_UART_RX_PIN GPIO_NUM_11  

// 推荐配置（示例）
#define SOFT_UART_TX_PIN GPIO_NUM_16  // 改为GPIO16
#define SOFT_UART_RX_PIN GPIO_NUM_17  // 改为GPIO17
```

### 可用引脚参考

**ESP32**：GPIO16, 17, 18, 19, 21, 22, 23, 25, 26, 27, 32, 33

**ESP32-S3**：GPIO1-GPIO9, GPIO16-GPIO21

**ESP32-C3**：GPIO2-GPIO10

## 编译和烧录

```bash
# 1. 进入项目目录
cd "/Users/qushangzhi/Desktop/test/xiaozhi-esp32-main 3"

# 2. 设置ESP-IDF环境
source /Users/qushangzhi/esp/esp-idf/export.sh

# 3. 配置项目（如需选择不同的芯片）
idf.py menuconfig

# 4. 编译项目
idf.py build

# 5. 烧录到设备
idf.py flash

# 6. 查看串口输出
idf.py monitor
```

## 硬件连接

### 方案1：连接USB转TTL模块测试

```
ESP32开发板      USB转TTL模块
━━━━━━━━━━━━━    ━━━━━━━━━━━
GPIO16 (TX)  →   RX
GPIO17 (RX)  ←   TX
GND          ━   GND
```

### 方案2：自环测试（无需外部设备）

```
ESP32开发板
━━━━━━━━━━
GPIO16 (TX) ━━━ GPIO17 (RX)
             ╰─────────╯
```

## 测试步骤

### 1. 启动监控
```bash
idf.py monitor
```

### 2. 观察日志输出

你会看到类似的输出：

```
I (1234) soft_uart_test: Initializing soft UART test...
I (1235) soft_uart: Soft UART initialized: TX=GPIO16, RX=GPIO17, Baud=9600
I (1236) soft_uart_test: Soft UART test initialized successfully
I (1237) soft_uart_test: Waiting for incoming data...
I (1238) soft_uart_test: Soft UART RX task started

# 每5秒自动发送测试数据
I (6000) soft_uart_test: Starting TX test...
I (6001) soft_uart_test: Sent: Test message #0
I (11001) soft_uart_test: Sent: Test message #1
```

### 3. 使用串口工具发送数据

打开串口调试工具（如 PuTTY、Arduino Serial Monitor）：

**配置参数：**
- 波特率：9600
- 数据位：8
- 停止位：1
- 校验位：无
- 流控制：无

**发送测试数据：**
```
Hello ESP32
```

**ESP32将输出：**
```
I (12345) soft_uart_test: Received: 0x48 [H]
I (12346) soft_uart_test: Received: 0x65 [e]
I (12347) soft_uart_test: Received: 0x6C [l]
I (12348) soft_uart_test: Received: 0x6C [l]
I (12349) soft_uart_test: Received: 0x6F [o]
I (12350) soft_uart_test: Received: 0x20 [ ]
I (12351) soft_uart_test: Received: 0x45 [E]
I (12352) soft_uart_test: Received: 0x53 [S]
I (12353) soft_uart_test: Received: 0x50 [P]
I (12354) soft_uart_test: Received: 0x33 [3]
I (12355) soft_uart_test: Received: 0x32 [2]
I (12356) soft_uart_test: Received: 0x0A [.]
I (12357) soft_uart_test: Received string: Hello ESP32
```

## 功能说明

软串口功能会自动执行：

1. **持续监听接收** - 实时接收RX引脚的数据
2. **打印接收数据** - 显示每个字节的十六进制和ASCII值
3. **自动发送测试** - 每5秒发送一条测试消息（可在代码中禁用）

## 修改波特率

在 `main/main.cc` 中修改：

```c
#define SOFT_UART_BAUD_RATE 9600  // 可改为 19200, 38400 等
```

**注意**：波特率越高，对时序要求越严格，建议不超过38400。

## 禁用自动测试发送

如果不需要自动发送测试数据，编辑 `main/soft_uart_test.c`，注释掉测试任务：

```c
void soft_uart_test_init(gpio_num_t tx_pin, gpio_num_t rx_pin, uint32_t baud_rate) {
    // ... 其他代码 ...
    
    // 创建接收任务
    xTaskCreate(soft_uart_rx_task, "soft_uart_rx", 4096, NULL, 10, NULL);
    
    // 注释掉这一行，禁用自动发送测试
    // xTaskCreate(soft_uart_tx_test_task, "soft_uart_tx_test", 2048, NULL, 5, NULL);
    
    // ... 其他代码 ...
}
```

## 退出监控模式

按 `Ctrl + ]` 退出 `idf.py monitor`

## 故障排除

| 问题 | 可能原因 | 解决方案 |
|------|---------|---------|
| 设备无法启动 | 使用了Flash引脚 | 修改为其他GPIO引脚 |
| 收不到数据 | 连接错误 | 检查TX-RX交叉连接 |
| 数据乱码 | 波特率不匹配 | 确保两端波特率一致 |
| 偶尔丢数据 | 波特率太高 | 降低到9600 |

## 完整文档

详细说明请查看：`SOFT_UART_README.md`

## 示例代码

### 手动发送数据

在你的代码中调用：

```c
extern "C" {
#include "soft_uart_test.h"
}

// 发送字符串
soft_uart_test_send("Hello World\r\n");
```

## 技术支持

如遇问题，请检查：
1. 引脚配置是否正确
2. 波特率是否匹配
3. 硬件连接是否正确（TX-RX交叉，共地）
4. 查看完整日志输出

---

**创建日期**: 2025-11-05  
**版本**: 1.0  
**适用项目**: xiaozhi-esp32

