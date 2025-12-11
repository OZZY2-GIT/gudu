# 软串口功能说明

## 概述

本项目已添加软件串口（Software UART）功能，支持在任意GPIO引脚上实现串口通信。

## 配置

当前配置位于 `main/main.cc` 中：

```c
#define SOFT_UART_TX_PIN GPIO_NUM_10  // TX引脚
#define SOFT_UART_RX_PIN GPIO_NUM_11  // RX引脚
#define SOFT_UART_BAUD_RATE 9600      // 波特率
```

### ⚠️ 重要警告

**GPIO10 和 GPIO11 通常连接到 ESP32 的内部 Flash！**

使用这些引脚可能导致：
- 设备无法启动
- Flash 读写错误
- 系统不稳定

### 推荐引脚替代方案

根据不同的 ESP32 开发板，推荐使用以下引脚：

#### ESP32 (Xtensa)
- TX: GPIO16, GPIO17, GPIO18, GPIO19, GPIO21, GPIO22, GPIO23
- RX: GPIO16, GPIO17, GPIO18, GPIO19, GPIO21, GPIO22, GPIO23

#### ESP32-S3
- TX: GPIO1, GPIO2, GPIO3, GPIO4, GPIO5, GPIO6, GPIO7, GPIO8, GPIO9
- RX: GPIO1, GPIO2, GPIO3, GPIO4, GPIO5, GPIO6, GPIO7, GPIO8, GPIO9

#### ESP32-C3
- TX: GPIO2, GPIO3, GPIO4, GPIO5, GPIO6, GPIO7, GPIO8, GPIO9
- RX: GPIO2, GPIO3, GPIO4, GPIO5, GPIO6, GPIO7, GPIO8, GPIO9

### 修改引脚配置

在 `main/main.cc` 中修改宏定义：

```c
// 示例：使用GPIO16和GPIO17
#define SOFT_UART_TX_PIN GPIO_NUM_16  // TX引脚
#define SOFT_UART_RX_PIN GPIO_NUM_17  // RX引脚
#define SOFT_UART_BAUD_RATE 9600      // 波特率
```

## 功能说明

### 自动功能

软串口启动后会自动执行以下操作：

1. **接收任务**：持续监听RX引脚，接收数据并打印
2. **测试发送任务**：每5秒自动发送一条测试消息

### 日志输出示例

```
I (1234) soft_uart_test: Initializing soft UART test...
W (1235) soft_uart_test: WARNING: GPIO10 and GPIO11 are typically connected to Flash!
W (1236) soft_uart_test: Using these pins may cause boot issues. Consider using other GPIO pins.
I (1237) soft_uart_test: TX Pin: GPIO10, RX Pin: GPIO11, Baud Rate: 9600
I (1238) soft_uart: Soft UART initialized: TX=GPIO10, RX=GPIO11, Baud=9600
I (1239) soft_uart_test: Soft UART test initialized successfully
I (1240) soft_uart_test: Waiting for incoming data...
I (1241) soft_uart_test: Soft UART RX task started

# 接收到数据时
I (5678) soft_uart_test: Received: 0x48 [H]
I (5679) soft_uart_test: Received: 0x65 [e]
I (5680) soft_uart_test: Received: 0x6C [l]
I (5681) soft_uart_test: Received: 0x6C [l]
I (5682) soft_uart_test: Received: 0x6F [o]
I (5683) soft_uart_test: Received: 0x0D [.]
I (5684) soft_uart_test: Received string: Hello

# 自动发送测试数据
I (6000) soft_uart_test: Starting TX test...
I (6001) soft_uart_test: Sent: Test message #0
I (11001) soft_uart_test: Sent: Test message #1
```

## API 接口

### 初始化

```c
void soft_uart_test_init(gpio_num_t tx_pin, gpio_num_t rx_pin, uint32_t baud_rate);
```

### 手动发送数据

```c
void soft_uart_test_send(const char *data);
```

示例：
```c
soft_uart_test_send("Hello World\r\n");
```

## 硬件连接

### 测试连接方式1：USB转TTL模块

```
ESP32          USB-TTL模块
TX (GPIO10) -> RX
RX (GPIO11) -> TX
GND         -> GND
```

### 测试连接方式2：环回测试（自发自收）

```
ESP32
TX (GPIO10) -> RX (GPIO11)
```

**注意**：需要在代码中修改引脚配置，避免使用GPIO10/11。

### 测试连接方式3：连接另一个ESP32

```
ESP32-A         ESP32-B
TX (GPIO16) -> RX (GPIO17)
RX (GPIO17) -> TX (GPIO16)
GND         -> GND
```

## 测试步骤

1. **编译并烧录程序**
   ```bash
   idf.py build
   idf.py flash
   ```

2. **监控串口输出**
   ```bash
   idf.py monitor
   ```

3. **发送测试数据**
   - 使用串口调试工具（如 PuTTY、minicom、Arduino Serial Monitor）
   - 配置：9600波特率，8数据位，1停止位，无校验
   - 连接到ESP32的软串口引脚
   - 发送数据并观察ESP32的日志输出

4. **观察自动发送**
   - 程序会每5秒自动发送一条测试消息
   - 可以在串口调试工具中看到接收到的数据

## 性能限制

由于是软件模拟的串口，存在以下限制：

1. **波特率限制**：
   - 推荐波特率：9600, 19200, 38400
   - 不推荐使用更高波特率（可能出现丢数据或错误）

2. **CPU占用**：
   - 接收使用GPIO中断，CPU占用较低
   - 发送时会短暂占用CPU，影响其他任务

3. **精度**：
   - 时序精度依赖于系统时钟
   - 不如硬件UART稳定

## 代码文件

- `main/soft_uart.h` - 软串口头文件
- `main/soft_uart.c` - 软串口实现
- `main/soft_uart_test.h` - 测试程序头文件
- `main/soft_uart_test.c` - 测试程序实现
- `main/main.cc` - 主程序（已集成软串口初始化）

## 故障排除

### 问题1：无法启动或频繁重启
**原因**：使用了GPIO10/11（Flash引脚）  
**解决**：修改为其他可用GPIO引脚

### 问题2：接收不到数据
**检查**：
- 硬件连接是否正确（TX-RX交叉连接）
- 波特率设置是否一致
- 引脚配置是否正确
- 是否有共地（GND连接）

### 问题3：数据乱码
**原因**：
- 波特率不匹配
- 硬件连接不稳定
- 波特率设置过高

**解决**：
- 检查波特率配置
- 使用推荐的低波特率（9600）
- 检查杜邦线质量和连接

### 问题4：丢失数据
**原因**：
- 接收队列满
- CPU负载过高
- 波特率过高

**解决**：
- 在 `soft_uart.c` 中增大 `RX_QUEUE_SIZE`
- 降低波特率
- 优化其他任务的CPU占用

## 禁用软串口

如果不需要软串口功能，在 `main/main.cc` 中注释掉初始化代码：

```c
// 注释掉这一行
// soft_uart_test_init(SOFT_UART_TX_PIN, SOFT_UART_RX_PIN, SOFT_UART_BAUD_RATE);
```

或者从 `main/CMakeLists.txt` 中移除：
```cmake
# 删除这两行
"soft_uart.c"
"soft_uart_test.c"
```

