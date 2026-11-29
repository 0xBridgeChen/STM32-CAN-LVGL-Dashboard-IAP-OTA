# 协议细节、ISO-TP 参数锚点与 FreeRTOS IPC 架构

> 返回主说明：[README.md](../README.md) · 硬件接线手册：[HARDWARE.md](./HARDWARE.md)

---

## 一、双端 FreeRTOS 多任务与 IPC 通信架构

```mermaid
flowchart LR
    subgraph TX["发送端网关 can_formalz_Send (STM32F103ZET6 · TIM7 时基)"]
        U2_ISR["USART2_IRQHandler<br/>(微秒级收字节)"] -->|"osMessageQueuePut"| Q_CMD["CommandQueue<br/>(64 x uint8_t)"]
        Q_CMD --> T_CMD["CommandTask (High)<br/>0xAF 帧头防错位 + 子ID校验"]
        T_CMD -->|"合法8字节入队"| Q_TX["CanTxQueue<br/>(64 x uint8_t)"]
        Q_TX --> T_CANTX["CanTxTask (Normal)<br/>注入 RollingCnt + CRC8<br/>调用 can_send_message(0x0B4)"]
        M_UART["UsartMutex<br/>(保护 USART1 printf)"] -.-> T_CMD
        M_UART -.-> T_CANTX
    end

    subgraph RX["接收端仪表 can_formal_recv (STM32F407VET6 · TIM7 时基)"]
        CAN_ISR["CAN1_RX0_IRQHandler<br/>(1B ID + 8B Data)"] -->|"osMessageQueuePut"| Q_RX["CanRxQueue<br/>(90 x uint8_t)"]
        Q_RX --> T_CAN["CanTask (High)<br/>1. 0x0B3 静止安全互锁 (Speed=0)<br/>2. 0x0B4 E2E CRC8 校验与解码"]
        T_GUI["GuiTask (Normal · 15ms)<br/>双指针一阶阻尼微步进 + lv_timer_handler"]
        T_RTC["RtcTask (Low · 1000ms)<br/>锁外读硬件 RTC + 锁内极速刷文本"]
        M_LVGL["LvglMutex<br/>(保护 LVGL 线程安全)"] -.-> T_CAN
        M_LVGL -.-> T_GUI
        M_LVGL -.-> T_RTC
    end

    T_CANTX ==>|"CAN 500kbps (0x0B4)"| CAN_ISR
```

对应工程实现：[`can_formalz_Send`](../can_formalz_Send) · [`can_formal_recv`](../can_formal_recv)

---

## 二、`0x0B4` 车辆控制指令矩阵（上位机串口 2 输入 vs CAN 总线 E2E 帧）

> **说明**：上位机串口助手发送 8 字节指令时，末尾 2 字节可直接填任意占位符（如 `AA AA`），[`can_formalz_Send`](../can_formalz_Send) 的 `CanTxTask` 会在发射前自动计算并覆写 `Byte6 (Rolling Counter, 0~15)` 与 `Byte7 (SAE J1850 CRC8, 多项式 0x1D / 初值 0xFF / 结果异或 0xFF)`。

| 子功能 (`Byte1`) | 上位机串口 2 发送示例 (HEX) | 功能说明 |
| :---: | :--- | :--- |
| **`0x01`** | `AF 01 1E 50 AA AA AA AA` | **转速与车速联动**：`0x1E (30)` → `3000 RPM`；`0x50 (80)` → `80 km/h`（发 `AF 01 00 00 AA AA AA AA` 归零解锁 OTA） |
| **`0x02`** | `AF 02 01 00 AA AA AA AA` | **水温报警灯**：`01` = 红色报警，`00` = 绿色正常 |
| **`0x03`** | `AF 03 01 00 AA AA AA AA` | **安全带指示灯**：`01` = 未系红色报警，`00` = 已系绿色正常 |
| **`0x04`** | `AF 04 01 00 AA AA AA AA` | **车灯指示灯**：`01` = 近光黄，`02` = 远光红，`00` = 正常绿 |
| **`0x05`** | `AF 05 01 00 AA AA AA AA` | **左转向灯**：`01` = 开启亮绿，`00` = 关闭暗灰 |
| **`0x06`** | `AF 06 14 1A 0B 07 AA AA` | **RTC 日期远程校准**：`0x14 (20)` 世纪，`0x1A (26)` 年，`0x0B (11)` 月，`0x07 (7)` 日 |
| **`0x07`** | `AF 07 15 1E 00 00 AA AA` | **RTC 时间远程校准**：`0x15 (21)` 时，`0x1E (30)` 分，`0x00 (00)` 秒 |

---

## 三、ISO 15765-2 (`lishen2/isotp-c`) 移植配置与源码锚点

Bootloader（[`can_formal_bootloader`](../can_formal_bootloader)）与刷写网关（[`can_formal_usb_tool`](../can_formal_usb_tool)）均基于开源 **`lishen2/isotp-c`** 移植，以下参数均可在对应源码行直接复核：

| 参数 / 机制 | 实际配置值 | 源码锚点 | 说明 |
|---|---|---|---|
| **Block Size (接收流控)** | `ISO_TP_DEFAULT_BLOCK_SIZE = 32`（Bootloader）<br>`ISO_TP_DEFAULT_BLOCK_SIZE = 128`（USB 网关） | [`can_formal_bootloader/code/isotp_config.h:7`](../can_formal_bootloader/code/isotp_config.h#L7)<br>[`can_formal_usb_tool/iso_tpif/isotp_config.h:7`](../can_formal_usb_tool/iso_tpif/isotp_config.h#L7) | Bootloader 每收 32 帧连续帧回复一次 FC 流控帧，防止 CAN RX FIFO 溢出 |
| **STmin (帧间最小间隔)** | `ISO_TP_DEFAULT_ST_MIN = 0` | [`can_formal_bootloader/code/isotp_config.h:12`](../can_formal_bootloader/code/isotp_config.h#L12)<br>[`can_formal_usb_tool/iso_tpif/isotp_config.h:12`](../can_formal_usb_tool/iso_tpif/isotp_config.h#L12) | 连续帧间隔 0 ms |
| **等待流控 / 响应超时** | `ISO_TP_MAX_WFT_NUMBER = 1`<br>`ISO_TP_DEFAULT_RESPONSE_TIMEOUT = 1000` | [`can_formal_bootloader/code/isotp_config.h:17,22`](../can_formal_bootloader/code/isotp_config.h#L17-L22)<br>[`can_formal_usb_tool/iso_tpif/isotp_config.h:17,22`](../can_formal_usb_tool/iso_tpif/isotp_config.h#L17-L22) | 默认 1000 ms 多帧响应超时 |
| **帧填充 (Padding)** | `ISO_TP_FRAME_PADDING` 已启用，填充值 `0x00` | [`can_formal_bootloader/code/isotp_config.h:26`](../can_formal_bootloader/code/isotp_config.h#L26)<br>[`can_formal_bootloader/code/isotp.c:50,76,131`](../can_formal_bootloader/code/isotp.c#L49-L137) | FC、SF 与尾包 CF 不足 8 字节均以 `0x00` 补齐至 8 字节发送 |
| **重组缓冲区与分片包头** | `ISOTP_BUFSIZE = 4096`<br>2048 B 数据 + 9 B 头（`0xAF` + 4B offset + 4B size） | [`can_formal_bootloader/code/iso_tp_cfg.c:25-60`](../can_formal_bootloader/code/iso_tp_cfg.c#L25-L60) | 每次经 `0x0B2` 传输最大 2057 字节逻辑帧 |
| **底层 Porting 接口** | `isotp_user_send_can` → `CAN1_Send_Msg`<br>`isotp_user_get_ms` → `HAL_GetTick`<br>`isotp_user_debug` → `printf` | [`can_formal_bootloader/code/isotp_porting.c:8-27`](../can_formal_bootloader/code/isotp_porting.c#L8-L27) | 对接 HAL CAN 发送与毫秒级时基 |
