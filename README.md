# FUJIFILMtopLCD

为 **FUJIFILM X-T5** 设计的 USB 肩屏固件，运行在 Waveshare ESP32-S3-LCD-1.47B 上。

通过 USB PTP 读取相机参数，在 172×320 屏幕上显示光圈、快门、ISO、曝光补偿、胶片模拟和拍摄模式。

> 本项目为**闭源免费固件（freeware）**。GitHub 仓库只提供文档与编译后的 Release，**不提供源代码**。
>
> 本项目与 FUJIFILM 无隶属、合作或背书关系。

![Release](https://img.shields.io/github/v/release/HDB-Studio/FUJIFILMtopLCD?include_prereleases)
![License](https://img.shields.io/badge/license-Freeware%20%28closed--source%29-orange)

## 功能

- X-T5 USB PTP 参数读取：光圈、快门、ISO、曝光补偿
- 胶片模拟：19 种 X-T5 模式的官方图标 + 二字缩写
- 拍摄模式：P / A / S / M
- 背部 RGB 灯：开机阶段与连接状态指示
- BOOT 键：单键切换三个页面
- LVGL 8.4 图形界面，固定 172×320 竖屏
- 非阻塞 USB / PTP 状态机，不阻塞 UI
- 只读 PTP，不修改相机设置

## 页面

| 页面 | 内容 |
| --- | --- |
| 曝光 | 光圈、快门、ISO、曝光补偿、胶片模拟、拍摄模式、连接状态 |
| 信息 | 型号、序列号、固件版本、链路状态、支持属性、USB 端点、事务计数、错误码 |
| 设置 | 固件版本、背光亮度、轮询间隔、按键说明 |

## 硬件

| 项目 | 说明 |
| --- | --- |
| 开发板 | Waveshare ESP32-S3-LCD-1.47B |
| 屏幕 | ST7789 172×320，SPI |
| Flash | 16 MB |
| PSRAM | 8 MB OPI |
| RGB 灯 | 单颗 WS2812，GPIO38 |
| 按键 | BOOT，GPIO0 |
| 相机 | FUJIFILM X-T5 |
| 连接 | USB-C OTG 转接 + 数据线 |

## 相机设置

1. 打开相机：`USB TETHER SHOOTING AUTO`。
2. 建议设置：`USB POWER SUPPLY OFF/COMM ON`，避免相机与开发板互相拉扯 VBUS。
3. 用数据线连接相机的 USB-C 口与开发板的 USB 口，开发板作为 USB Host 为相机提供 VBUS。
4. 保持相机开机；关机状态下相机会进入充电模式，PTP 不可用。

## 烧录

Release 中提供两个文件：

- `FUJIFILMtopLCD-v0.1.0-full.bin`：16 MB 完整镜像，包含 bootloader、分区表和应用程序，**首次烧录请用这个**。
- `FUJIFILMtopLCD-v0.1.0-app.bin`：仅应用程序，适合已经烧过完整镜像、只升级应用的情况。

### 完整镜像（0x0）

```bash
esptool.py --chip esp32s3 -p COM5 -b 921600 write_flash \
  --flash_mode qio --flash_freq 80m --flash_size 16MB \
  0x0 FUJIFILMtopLCD-v0.1.0-full.bin
```

Windows 也可以使用 Espressif Flash Download Tool：选择 ESP32-S3、16MB Flash，把完整镜像写到 `0x0`。

### 仅应用（0x10000）

```bash
esptool.py --chip esp32s3 -p COM5 -b 921600 write_flash \
  0x10000 FUJIFILMtopLCD-v0.1.0-app.bin
```

烧录完成后按一次 RESET。正常启动时，背部 RGB 灯会依次显示白、蓝、青、绿、琥珀，然后进入连接状态。

## 使用

### BOOT 键

- 单击：曝光 → 信息 → 设置 → 循环。
- 长按：暂无功能。

### RGB 状态灯

开机阶段：

| 阶段 | 灯效 |
| --- | --- |
| 上电 | 白色常亮 |
| 屏幕初始化完成 | 蓝色常亮 |
| UI 建立完成 | 青色常亮 |
| USB Host 就绪 | 绿色常亮 |
| 等待相机 / PTP | 琥珀色呼吸 |
| 开机失败 | 红色常亮 |

开机完成后：

| 状态 | 灯效 |
| --- | --- |
| PTP Ready | 绿色慢呼吸 |
| Session Open | 青色呼吸 |
| 枚举 / 重连 | 琥珀色呼吸 |
| 未连接 | 红色慢呼吸 |
| PTP 错误 | 红色双闪 |

### 串口日志（可选）

UART0，115200，GPIO43/44。可查看 PTP DeviceInfo、支持的属性列表和错误码。

## 兼容性

- 目标机型：FUJIFILM X-T5。
- 其他 X-Processor 5 机型可能可用，但未测试；胶片模拟数值映射可能不同。
- 相机不支持的属性会显示 `--`，不影响其他数值。

## 已知限制

- 不支持电池电量、水平仪、Wi-Fi / BLE、触摸。
- 胶片模拟图标覆盖 19 种 X-T5 模式；旧机型的 Sepia 值回退为文字缩写。
- 需要开发板为相机提供稳定 VBUS；供电不足会导致枚举失败。
- 非官方项目，Fujifilm 不提供技术支持。

## 下载

最新固件与历史版本：

**https://github.com/HDB-Studio/FUJIFILMtopLCD/releases**

每次构建都会以 **prerelease** 形式发布编译后的二进制文件。

## 版本

### v0.1.0 Beta 1（2026-12-06）

- 首个公开预览版
- X-T5 PTP 读取：光圈、快门、ISO、曝光补偿
- 19 种胶片模拟官方图标 + 二字缩写
- P/A/S/M 拍摄模式显示
- 背部 RGB 开机阶段与连接状态
- BOOT 单键三页切换
- LVGL 172×320 界面

## 许可证

本项目为**闭源免费固件**，仅提供编译后的二进制文件。

- 允许：个人、非商业用途免费下载和使用。
- 不允许：转售、再分发、修改、逆向工程后发布衍生版本、商业使用。
- 不提供源代码，也不提供编译/二次开发支持。
- 公开仓库可见不代表开源。

完整条款见 [LICENSE](LICENSE)。

## 第三方组件

固件包含以下开源组件，它们分别遵循自己的许可证：

| 组件 | 许可证 |
| --- | --- |
| [LVGL](https://github.com/lvgl/lvgl) 8.4.0 | MIT |
| [Arduino_GFX](https://github.com/moononournation/Arduino_GFX) 1.7.0 | BSD |
| [Button2](https://github.com/LennartHennigs/Button2) 2.7.0 | MIT |
| [ESP32 Arduino Core](https://github.com/espressif/arduino-esp32) 3.1.1 | LGPL-2.1 |
| [ESP-IDF](https://github.com/espressif/esp-idf) | Apache-2.0 |

胶片模拟图标字形取自 FUJIFILM X-T5 官方手册，版权归 FUJIFILM Corporation 所有，仅用于兼容性标识。若权利人要求，会立即移除相关资源。

## 免责声明

- FUJIFILM、X-T5 是 FUJIFILM Corporation 的商标。
- 本项目为非官方 DIY 项目，与 FUJIFILM 无隶属、合作或背书关系。
- 使用非官方 USB Host 设备可能影响相机保修；使用风险自负。
- 固件按“现状”提供，不提供任何明示或暗示担保。
