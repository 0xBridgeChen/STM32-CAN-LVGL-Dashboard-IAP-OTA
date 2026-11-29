<div align="center">

# 基于 STM32F407 + STM32F103 的车载 CAN 数字仪表盘与跨网段 ISO-TP OTA 刷写系统

**V2.0 FreeRTOS 版 · 桌面汽车电子 HIL 实验台架**

`STM32F407VET6 仪表 ECU` · `STM32F103ZET6 刷写网关/发送端` · `CAN 500 kbps (83.33%)` · `ISO 15765-2 (ISO-TP)` · `FreeRTOS` · `LVGL 8.3.11`

[![Repo Hygiene & Static Analysis](../../actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml)
[![GitHub Release](https://img.shields.io/github/v/release/0xBridgeChen/STM32-CAN-LVGL-Dashboard-IAP-OTA)](../../releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

</div>

---

> **项目定位**：面向汽车电子数字仪表与车内刷写场景的桌面双节点 HIL 台架——采用 **STM32F103ZET6（FreeRTOS 数据网关 / Ymodem 刷写工具）+ STM32F407VET6（FreeRTOS 数字仪表 ECU）** 物理 CAN 2.0B 网络，实现 **480×320 双表盘 / 黑猫警长双主题渲染（双指针一阶阻尼微步进）** 与 **跨 CAN 网段双 APP 互刷**。
>
> **详细资料**：硬件 BOM 与 F407/F103 完整引脚接线表见 [`docs/HARDWARE.md`](./docs/HARDWARE.md) · FreeRTOS 任务 IPC 细节、`0x0B4` HEX 测试指令表与 `ISO-TP` 参数源码锚点见 [`docs/PROTOCOL.md`](./docs/PROTOCOL.md)。

### 核心亮点

- **双端 FreeRTOS 解耦与 IPC 保护**：接收端拆分为 `CanTask` / `GuiTask (15ms)` / `RtcTask` + `CanRxQueue` + `LvglMutex`；发送端拆分为 `CommandTask` / `CanTxTask` + 双队列 + `UsartMutex`，避免串口与中断阻塞 UI 刷新。
- **行车静止安全互锁（参考 UDS `NRC 0x22`）**：收到 `0x0B3` 升级请求时校验 `speed == 0 && Rpm == 0`，行车中直接拒绝进入 Bootloader 并打印 `NRC 0x22` 日志。
- **CAN 报文 E2E 保护（参考 AUTOSAR Profile 1）**：`0x0B4` 报文自动注入 `Byte6 = Rolling Counter (0~15)` 与 `Byte7 = SAE J1850 CRC8 (0x1D)`，接收端逐帧校验并丢弃错包。
- **Ymodem → ISO-TP 跨网段互刷**：基于 `lishen2/isotp-c` 实现 `SF/FF/CF/FC` 流控传输（每块 `2048 B + 9 B` 头），配合三段式 Flash 分区实现 APP1 ⇄ APP2 反复互升。

## 一、系统架构与工程目录

```mermaid
flowchart LR
    PC["PC 串口 / Ymodem<br/>(115200 8N1)"] -->|"AF 00 01 FA + .bin"| TOOL["can_formal_usb_tool<br/>Ymodem → ISO-TP 网关"]
    SEND["can_formalz_Send (FreeRTOS)<br/>CommandTask + CanTxTask + E2E CRC8"] -->|"CAN 0x0B4 (RollingCnt + CRC8)"| APP1
    TOOL <-->|"CAN 500kbps: 0x0B3 / 0x0D3 / 0x0B2 / 0x0B1"| BOOT
    subgraph F407["STM32F407VET6 仪表 ECU (ST7796S 480×320)"]
        BOOT["Bootloader (0x08000000, 48KB)"] --- PARAM["info.bin 参数区 (0x0800C000, 16KB)"]
        PARAM --- APP1["APP1 双表盘 FreeRTOS (0x08010000)"]
        PARAM --- APP2["APP2 黑猫警长主题 (0x08010000)"]
    end
```

```text
.
├── can_formal_bootloader/   # F407 Bootloader (0x08000000, 校验 MSP 与 ota_flag, ISO-TP 烧写)
├── can_formal_recv/         # F407 APP1 (0x08010000, FreeRTOS 双表盘 + NRC 0x22 互锁 + CRC8 校验)
├── can_formal_app2/         # F407 APP2 (0x08010000, 黑猫警长主题座舱, 支持与 APP1 互升)
├── can_formal_usb_tool/     # F103 OTA 刷写网关 (USART2 Ymodem 接包 → ISO-TP 0x0B2 分块发送)
├── can_formalz_Send/        # F103 车辆仿真发送端 (FreeRTOS 双任务, 注入 RollingCnt 与 CRC8)
├── docs/                    # 硬件接线表 (HARDWARE.md) 与协议/IPC/ISO-TP 源码锚点 (PROTOCOL.md)
└── ui_assets/               # SquareLine UI 原始切图素材归档 (已编译为工程内 ui_img_*.c)
```

| 版本里程碑 | 定位与核心演进 |
| :--- | :--- |
| **V1.0** | F103ZET6 ⇄ F407VET6 `500 kbps` CAN 通信、LVGL 8.3.11 双主题 UI、三段式 Bootloader 与 Ymodem → ISO-TP 双 APP 互刷闭环。 |
| **V2.0 (当前)** | 双端 FreeRTOS 化重构、行车静止刷写互锁 (`NRC 0x22`)、`0x0B4` E2E (`RollingCnt` + `CRC8`)；实测性能记录与已知边界见 [§五](#五已知限制与后续计划)。 |

## 二、STM32F407VET6 内部 Flash 分区设计

| 扇区编号 | 地址范围 | 容量 | 分区角色 | 关键设计说明 |
| :--- | :--- | :---: | :--- | :--- |
| **Sector 0 ~ 2** | `0x08000000 ~ 0x0800BFFF` | 48 KB | **Bootloader 区** | 存放引导程序、Flash 擦写驱动与 ISO-TP 协议栈，升级过程不擦除；APP 区刷写中断时仍可重进等待刷写（整包校验与回滚见 [§五](#五已知限制与后续计划)）。 |
| **Sector 3** | `0x0800C000 ~ 0x0800FFFF` | 16 KB | **参数区 (`info.bin`)** | 存放 12 字节配置结构体（魔数 `AA BB CC DD` + 版本号 + `ota_flag` + 校验和），跨软复位传递升级请求。 |
| **Sector 4 ~ 7** | `0x08010000 ~ 0x0807FFFF` | 448 KB | **用户 APP 区** | 存放 `APP_Car_v2_freertos.bin` 或 `app2_agy.bin`，APP 入口重映射 `SCB->VTOR = 0x08010000` 并开启全局中断。 |

## 三、CAN 总线通信矩阵 (`500 kbps`，采样点 `83.33%`)

| CAN ID | 方向 | 报文名称 | 长度 | 载荷定义与作用 |
| :--- | :---: | :--- | :---: | :--- |
| **`0x0B3`** | ZET6 → F407 | `CAN_ID_CALL_OTA` | 8 B | `BE AD BE EF 01 AA AA AA`：请求进入 OTA（触发 F407 **静止互锁**）<br/>`BE AD BE EF 02 AA AA AA`：通知传输结束，校验并跳转新 APP |
| **`0x0D3`** | F407 → ZET6 | `CAN_ID_CALL_OTA_ACK` | 8 B | `BE AD BE EF 01 AA AA AA`：F407 通过互锁并擦除 Sector 4~7，通知网关启动 Ymodem |
| **`0x0B2`** | ZET6 → F407 | `CAN_ID_OTA_SEND` | 8 B | ISO 15765-2 (`ISO-TP`) 首帧 FF 与连续帧 CF，每次传输 `2048 B + 9 B 包头` |
| **`0x0B1`** | F407 → ZET6 | `CAN_ID_OTA_RECV` | 8 B | ISO 15765-2 (`ISO-TP`) 流控帧 FC，控制网关发送节奏（`BS=32 / STmin=0`） |
| **`0x0B4`** | ZET6 → F407 | `CAN_ID_UI` | 8 B | `Byte0=0xAF` + `Byte1=子功能(0x01~0x07)` + `Byte2~5=参数` + `Byte6=RollingCnt` + `Byte7=CRC8` |

> 完整 `0x0B4` 上位机测试指令与 `ISO-TP` 移植参数源码行号见 [`docs/PROTOCOL.md`](./docs/PROTOCOL.md)。

## 四、编译构建与 OTA 升级演示

- **IDE 与编译器**：Keil MDK-ARM v5 + **ARM Compiler 5 (`ARMCC / uAC6=0`)**

| 子工程 | Keil 工程文件 | 目标芯片 | IROM1 起始地址 / 大小 |
|---|---|---|---|
| Bootloader | [`can_formal_bootloader/MDK-ARM/can_test01.uvprojx`](./can_formal_bootloader/MDK-ARM/can_test01.uvprojx) | `STM32F407VETx` | `0x08000000` / `0xC000` (48 KB) |
| APP1（双表盘） | [`can_formal_recv/MDK-ARM/can_test01.uvprojx`](./can_formal_recv/MDK-ARM/can_test01.uvprojx) | `STM32F407VETx` | `0x08010000` / `0x70000` (448 KB) |
| APP2（黑猫警长） | [`can_formal_app2/MDK-ARM/can_test01.uvprojx`](./can_formal_app2/MDK-ARM/can_test01.uvprojx) | `STM32F407VETx` | `0x08010000` / `0x70000` (448 KB) |
| 刷写网关 | [`can_formal_usb_tool/MDK-ARM/usb_tool.uvprojx`](./can_formal_usb_tool/MDK-ARM/usb_tool.uvprojx) | `STM32F103ZETx` | `0x08000000` / `0x80000` (512 KB) |
| 车辆仿真发送端 | [`can_formalz_Send/MDK-ARM/can_teat01z.uvprojx`](./can_formalz_Send/MDK-ARM/can_teat01z.uvprojx) | `STM32F103ZETx` | `0x08000000` / `0x80000` (512 KB) |

- **成品获取与 `.bin` 导出**：仓库已将 `.hex/.bin` 移出 Git 跟踪，请从 [**GitHub Releases**](../../releases/latest) 下载（附 `SHA256SUMS.txt` 校验清单；演示请刷 `APP_Car_v2_freertos.bin`，`APP_Car_v1_legacy.bin` 仅作无互锁旧版对照）。修改代码后可在 `can_formal_recv/MDK-ARM` 下执行：
  ```bash
  fromelf --bin --output=APP_Car_v2_freertos.bin can_test01/can_test01.axf
  ```
- **台架快跑步骤**：
  1. **烧录初始固件**：F407 烧录 Bootloader (`0x08000000`) + APP1 (`0x08010000`)；F103 按需烧录 `can_formal_usb_tool`（OTA）或 `can_formalz_Send`（仪表联动）。
  2. **物理接线**：按 [`docs/HARDWARE.md`](./docs/HARDWARE.md) 连接双板 `CANH/CANL/GND` 及网关 `USART2 (PA2/PA3, 115200 8N1)`。
  3. **触发与验证**：确保车速/转速归零后向串口 2 按 HEX 发送 **`AF 00 01 FA`**，收到 `CCCCC...` 后用 Ymodem 发送 `app2_agy.bin` 或 `APP_Car_v2_freertos.bin` 即完成互刷；行车中触发将被拦截并打印 `[Safe-OTA] REJECTED (NRC 0x22)! Vehicle moving...`。

## 五、已知限制与后续计划

> 本节如实记录当前版本的边界，以及下一步要补的工程化内容。

### 5.1 已知限制

| 项目 | 当前状态 | 影响 |
| :--- | :--- | :--- |
| 固件完整性校验 | Bootloader 仅检查 APP 向量表的 `MSP` 与 `Reset_Handler` 是否合法；`checksum` 仅用于 12 字节参数区（累加和） | 刷写中断后，向量表合法但后续内容不完整的 APP 可能通过检查并跳转后异常 |
| 回滚 / 看门狗 | 单 APP 区，无 A/B 分区，无启动确认与回滚，未启用独立看门狗 (IWDG) | 新固件运行异常时无法自动回到 Bootloader |
| 固件认证 / 加密 | 无签名、无加密 | 不防恶意固件，仅适用于实验台架 |
| Rolling Counter | 发送端生成，接收端目前仅校验 CRC8，未检查计数器连续性 | 暂不能检测丢帧 / 重放 |
| 刷写协议 | 自定义 `0x0B3 / 0x0D3` 握手 + ISO-TP 传输块，未实现 UDS 服务（`0x10 / 0x27 / 0x34 / 0x36 / 0x37 / 0x31`） | 与真实 ECU 刷写流程存在差距 |
| 性能数据 | 帧率、中断耗时、持锁时间尚未形成可复现的测量记录 | 以实测为准，避免引用未验证数字 |

### 5.2 后续计划（按优先级）

1. **整包 CRC32**：固件携带长度 / 版本 / CRC32，刷写完成校验通过后才置 `valid` 标志，Bootloader 每次启动复核。
2. **启动确认 + IWDG 回滚**：APP 启动后确认一次，连续 N 次未确认则回到 Bootloader 等待刷写。
3. **Rolling Counter 连续性检测**：接收端统计错帧 / 丢帧数，通过串口命令或界面展示。
4. **实测与故障注入**：用 DWT 周期计数器或逻辑分析仪测量中断耗时与持锁时间；覆盖刷写中途断电、发送坏包、拔 CAN 线三个场景，并附波形截图与演示视频。
5. **（可选）UDS 子集**：以标准诊断服务替换自定义刷写握手。

## 六、第三方代码与致谢

| 组件 | 来源 | 本项目中的用途 |
| :--- | :--- | :--- |
| ISO-TP 协议栈 | [`lishen2/isotp-c`](https://github.com/lishen2/isotp-c) | 经 `isotp_porting` 适配 CAN 驱动与时基（配置锚点见 [`docs/PROTOCOL.md`](./docs/PROTOCOL.md)） |
| Ymodem | ST 官方 IAP 例程 (MCD Application Team) | 接收 PC 端固件并按块转发到 CAN |
| LVGL 8.3.11 | https://github.com/lvgl/lvgl | 仪表 UI 渲染 |
| SquareLine Studio | 商业 UI 设计工具 | 生成 `ui_Screen1` / `ui_helpers` 等 UI 代码 |
| STM32 HAL / FreeRTOS | STMicroelectronics / CubeMX 生成 | 外设驱动与 RTOS 内核 |
