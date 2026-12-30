# ESP32-S3 便携式脱机 SWD 烧录器（OTAtool）· 项目技术展示

![MCU](https://img.shields.io/badge/MCU-ESP32--S3-E7352C?style=flat-square)
![Framework](https://img.shields.io/badge/Framework-ESP--IDF%20v6%20%7C%20FreeRTOS-007ACC?style=flat-square)
![UI](https://img.shields.io/badge/UI-LVGL%209.4%20(320x240)-4CAF50?style=flat-square)
![Target](https://img.shields.io/badge/Target-STM32%20F1%20%7C%20F4%20%7C%20G4-03234B?style=flat-square)

> **展示说明**：本仓库为个人参与研发的嵌入式项目**架构设计、界面效果与工程排错复盘展示**。出于商业项目保密规范，本仓库**不含任何生产源码、密钥与内部服务器信息**，仅呈现脱敏后的技术架构与实机同源渲染界面。

---

## 一、项目简介

一台**无需连接电脑、掌上即用的便携式脱机 SWD 烧录器**。

针对产线与售后现场给多型号 STM32 目标板刷写固件时，必须携带笔记本电脑与仿真器、人工选错版本等痛点，基于 **ESP32-S3 + 320×240 电容触摸屏 + 锂电池供电**，实现：

- **脱机便携烧录**：开机连 Wi-Fi 拉取固件清单与镜像缓存在本机 SPIFFS，通过 SWD 三线（`SWDIO / SWCLK / nRESET`）直接离线刷写目标板；
- **动态烧录算法库**：支持从服务端在线下载不同 STM32 系列的 Flash 烧录算法包覆盖内置算法，免重编烧录器固件即可扩展兼容型号（已支持 `STM32F103 / F105 / F407 / G474`）；
- **安全传输与自升级**：支持 HTTP `Range` 断点续传、AES-GCM/CTR 加密信封 + HMAC 防重放、PSRAM 流式解密直写 SPIFFS 与 MD5 校验；烧录失败自动保持目标复位态保护现场；设备自身基于 ESP32 双 OTA 分区支持失败自动回滚；
- **免电脑配网**：内置 AP 热点与本地 Web 配置页，手机浏览器即可配置网络与服务端参数。

### 硬件规格

| 模块 | 规格说明 |
| :--- | :--- |
| **主控** | ESP32-S3，双核 240 MHz，16 MB QSPI Flash，8 MB OPI PSRAM |
| **显示** | ILI9341 240×320（横屏逻辑 320×240，SPI2） |
| **触控** | FT6336 电容触摸屏（I²C） |
| **目标接口** | SWD 三线（SWDIO / SWCLK / nRESET）+ 3V3 / GND |
| **供电** | 内置锂电池 + ADC 分压电量采样 |

---

## 二、系统总体架构

![系统总体架构图](./images/architecture.png)

### 1. ESP32-S3 双核任务架构（FreeRTOS）

通过严格核间分工与 UI 平台解耦，确保 Wi-Fi 下载与 SWD 高频位带烧录期间界面零卡顿：

```mermaid
flowchart LR
    subgraph CPU0["CPU0 · 业务核（FreeRTOS）"]
        WIFI["Wi-Fi / HTTP 探测"]
        DL["Range 断点下载 + AES-CTR 流式解密"]
        SWD["SWD 烧录任务（最高业务优先级 prio=6）"]
        PROBE["2s 目标 IDCODE 探测（prio=4）"]
    end

    subgraph SYNC["跨核同步"]
        LOCK["LVGL 互斥锁 + 共享状态"]
    end

    subgraph CPU1["CPU1 · UI 渲染核"]
        LVGL["LVGL 9.4 独占渲染任务（prio=2）<br/>320×240 ILI9341 + FT6336 触控"]
    end

    CPU0 --> LOCK --> CPU1
```

### 2. 端到端下载与 SWD 离线烧录时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 操作者（320×240 触摸屏）
    participant D as ESP32-S3 烧录器
    participant S as 固件管理服务端
    participant T as STM32 目标板（SWD）

    U->>D: 选择目标设备与版本，点击「下载」
    D->>S: 携带安全信封申请下载许可
    S-->>D: 返回单次许可与文件密钥
    D->>S: HTTP Range 断点分段拉取密文
    D->>D: PSRAM 流式解密 + 实时算 MD5 → 写入 SPIFFS 缓存
    U->>D: 接上 SWD 排针，点击「升级」
    D->>T: 线复位读 IDCODE → 挂起核 → 写 Flash 算法到 SRAM → 擦除/分页编程/校验
    T-->>D: 校验通过，复位运行新固件（失败则停在复位态保护现场）
```

---

## 三、LVGL 9.4 触控界面实拍（320×240 横屏同源渲染）

> 以下画面由 **PC 端 SDL2 + LVGL 9.4 同源模拟器**直接编译同一份板载 `ui/` 代码渲染输出，界面层与 ESP-IDF 硬件完全解耦。

| 固件管理（设备卡片与版本列表） | 动态算法库管理（本地 / 在线算法包） |
| :---: | :---: |
| ![固件管理界面](./images/fw_expanded.png) | ![算法库管理界面](./images/algo.png) |

| 设备双槽自升级进度弹窗 | 分组折叠设置界面 |
| :---: | :---: |
| ![设备自升级进度](./images/dialog_progress.png) | ![分组设置界面](./images/settings.png) |

---

## 四、核心技术实现与真机排错复盘

### 1. 基于开源 DAPLink 的 SWD 烧录适配与抢占断联定位
- **分层封装**：基于开源 DAPLink 架构将 SWD 编程器分为 `GPIO 位带板级层 → SWD 底层事务层 → Host (DP/AP) 访问层 → 高层擦/写/校验编排层`，支持解析 Intel HEX 并动态加载目标芯片的 Flash 烧录算法到目标 SRAM 执行页编程。
- **排错复盘**：联调中发现直连静态对象存储时烧录稳定，切换至带许可交互的业务模式后偶发 SWD 断联。定位根因为 SWD 位带仅在单事务内关中断，事务间隙与同在 CPU0、同优先级（prio=5）的编排任务发生时间片抢占，打断擦写时序。通过将 SWD 升级任务提升至最高业务级（prio=6）、固化 Turnaround 为 1 拍并调校三档读写时钟，彻底消除断联，**高速模式实测达写 ~575 kHz / 读 ~345 kHz 稳定烧录**。

### 2. SPIFFS 短文件名与流式解密空间优化
- **问题**：SPIFFS 路径长度受限（31 字符），且先将密文 `.enc` 落盘再解密会使可用缓存空间减半。
- **优化**：采用 `FNV-1a` 8 位哈希配合 `.devmap` 索引映射长设备名；利用板载 8 MB PSRAM 作为密文流式缓冲，边收边执行 AES-CTR 解密与增量 MD5 校验后直写 SPIFFS，消除中间密文文件，**可用固件缓存空间提升至 ~7.6 MB**。

### 3. 首次上电格式化黑屏体验优化
- **问题**：新机首次上电格式化 SPIFFS 分区耗时较长，传统“先初始化存储再点屏”会导致长时间黑屏。
- **优化**：重构 `app_main` 启动时序，优先初始化 ILI9341 屏幕与 LVGL 并拉起开机进度屏保，再顺序挂载 SPIFFS、算法分区与外部中文字库分区，全程平滑显示进度。

### 4. 同源 PC LVGL 模拟器与全链路验证提效
- 将全部 `ui/` 代码与硬件平台隔离（仅调用标准 LVGL API），配套搭建 PC 端 SDL2 + LVGL 9.4 模拟器，实现界面改版秒级预览；
- 借助 AI 辅助编程工具链快速构建配套 Python FastAPI + SQLite 管理后台与模拟设备自检脚本，个人负责通信协议规范定义、嵌入式端加密校验实现与端到端联调验收。

---

## 五、技术栈清单

- **嵌入式主控与系统**：ESP32-S3（双核 240 MHz / 16 MB Flash / 8 MB PSRAM）、ESP-IDF v6、FreeRTOS
- **图形界面与外设**：LVGL 9.4、ILI9341（SPI）、FT6336（I²C）、PC SDL2 同源模拟器
- **协议、存储与安全**：SWD（基于开源 DAPLink 适配）、Intel HEX、Wi-Fi（STA/AP）、HTTP/Range 断点续传、AES-GCM/CTR、HMAC、MD5、SPIFFS、NVS、ESP32 双 OTA 分区自动回滚
- **联调与工程配套**：Python FastAPI + SQLite（AI 辅助搭建调试与管理闭环）、Git、CMake
