# FUJIFILMtopLCD

為 **FUJIFILM X 系列** 設計的 USB 肩屏韌體，運行在 Waveshare ESP32-S3-LCD-1.47B 上。

透過 USB PTP 讀取相機參數，在 172×320 螢幕上顯示光圈、快門、ISO、曝光補償、軟片模擬與拍攝模式。

> 本專案為**閉源免費韌體（freeware）**。GitHub 倉庫只提供文件與編譯後的 Release，**不提供原始碼**。
>
> 本專案與 FUJIFILM 無隸屬、合作或背書關係。

![Release](https://img.shields.io/github/v/release/HDB-Studio/FUJIFILMtopLCD?include_prereleases)
![License](https://img.shields.io/badge/license-Freeware%20%28closed--source%29-orange)

## 功能

- Fujifilm X 系列 USB PTP 參數讀取：光圈、快門、ISO、曝光補償
- 軟片模擬：內建 19 種常見模式的官方圖示 + 二字縮寫（依機型支援）
- 拍攝模式：P / A / S / M
- 背部 RGB 燈：開機階段與連線狀態指示
- BOOT 鍵：單鍵切換三個頁面
- LVGL 8.4 圖形介面，固定 172×320 直向
- 非阻塞 USB / PTP 狀態機，不阻塞 UI
- 只讀 PTP，不修改相機設定

## 頁面

| 頁面 | 內容 |
| --- | --- |
| 曝光 | 光圈、快門、ISO、曝光補償、軟片模擬、拍攝模式、連線狀態 |
| 資訊 | 型號、序號、韌體版本、鏈路狀態、支援屬性、USB 端點、事務計數、錯誤碼 |
| 設定 | 韌體版本、背光亮度、輪詢間隔、按鍵說明 |

## 硬體

| 項目 | 說明 |
| --- | --- |
| 開發板 | Waveshare ESP32-S3-LCD-1.47B |
| 螢幕 | ST7789 172×320，SPI |
| Flash | 16 MB |
| PSRAM | 8 MB OPI |
| RGB 燈 | 單顆 WS2812，GPIO38 |
| 按鍵 | BOOT，GPIO0 |
| 相機 | Fujifilm X 系列（USB PTP） |
| 連線 | USB-C OTG 轉接 + 資料線 |

## 相機設定

1. 開啟相機：`USB TETHER SHOOTING AUTO`。
2. 建議設定：`USB POWER SUPPLY OFF/COMM ON`，避免相機與開發板互相拉扯 VBUS。
3. 用資料線連接相機的 USB-C 口與開發板的 USB 口，開發板作為 USB Host 為相機提供 VBUS。
4. 保持相機開機；關機狀態下相機會進入充電模式，PTP 不可用。

## 燒錄

Release 中提供兩個檔案：

- `FUJIFILMtopLCD-v0.1.0-full.bin`：16 MB 完整映像檔，包含 bootloader、分區表與應用程式，**首次燒錄請用這個**。
- `FUJIFILMtopLCD-v0.1.0-app.bin`：僅應用程式，適合已經燒過完整映像檔、只升級應用的情況。

### 完整映像檔（0x0）

```bash
esptool.py --chip esp32s3 -p COM5 -b 921600 write_flash \
  --flash_mode qio --flash_freq 80m --flash_size 16MB \
  0x0 FUJIFILMtopLCD-v0.1.0-full.bin
```

Windows 也可以使用 Espressif Flash Download Tool：選擇 ESP32-S3、16MB Flash，把完整映像檔寫到 `0x0`。

### 僅應用程式（0x10000）

```bash
esptool.py --chip esp32s3 -p COM5 -b 921600 write_flash \
  0x10000 FUJIFILMtopLCD-v0.1.0-app.bin
```

燒錄完成後按一次 RESET。正常啟動時，背部 RGB 燈會依次顯示白、藍、青、綠、琥珀，然後進入連線狀態。

## 使用

### BOOT 鍵

- 單擊：曝光 → 資訊 → 設定 → 循環。
- 長按：暫無功能。

### RGB 狀態燈

開機階段：

| 階段 | 燈效 |
| --- | --- |
| 上電 | 白色常亮 |
| 螢幕初始化完成 | 藍色常亮 |
| UI 建立完成 | 青色常亮 |
| USB Host 就緒 | 綠色常亮 |
| 等待相機 / PTP | 琥珀色呼吸 |
| 開機失敗 | 紅色常亮 |

開機完成後：

| 狀態 | 燈效 |
| --- | --- |
| PTP Ready | 綠色慢呼吸 |
| Session Open | 青色呼吸 |
| 列舉 / 重連 | 琥珀色呼吸 |
| 未連線 | 紅色慢呼吸 |
| PTP 錯誤 | 紅色雙閃 |

### 串口日誌（選用）

UART0，115200，GPIO43/44。可查看 PTP DeviceInfo、支援的屬性列表與錯誤碼。

## 支援列表

| 系列 | 狀態 | 備註 |
| --- | --- | --- |
| Fujifilm X 系列 | 支援 | USB PTP / TETHER SHOOTING |
| Fujifilm GFX 系列 | 未測試 | 協議與屬性可能不同 |

- 不同 X 系列機型的可用屬性與軟片模擬數值可能不同。
- 相機不支援的屬性會顯示 `--`，不影響其他數值。

## 已知限制

- 不支援電池電量、水平儀、Wi-Fi / BLE、觸控。
- 軟片模擬圖示涵蓋 19 種常見模式；依機型可能缺少或多出；舊機型的 Sepia 值回退為文字縮寫。
- 需要開發板為相機提供穩定 VBUS；供電不足會導致列舉失敗。
- 非官方專案，Fujifilm 不提供技術支援。

## 下載

最新韌體與歷史版本：

**https://github.com/HDB-Studio/FUJIFILMtopLCD/releases**

每次建置都會以 **prerelease** 形式發布編譯後的二進位檔。

## 版本

### v0.1.0 Beta 2（2026-12-06）

- 修正 `task_wdt: TWDT already initialized` 重複初始化錯誤
- 其餘功能同 Beta 1

### v0.1.0 Beta 1（2026-12-06）

- 首個公開預覽版
- Fujifilm X 系列 PTP 讀取：光圈、快門、ISO、曝光補償
- 19 種軟片模擬官方圖示 + 二字縮寫
- P/A/S/M 拍攝模式顯示
- 背部 RGB 開機階段與連線狀態
- BOOT 單鍵三頁切換
- LVGL 172×320 介面

## 授權條款

本專案為**閉源免費韌體**，僅提供編譯後的二進位檔。

- 允許：個人、非商業用途免費下載與使用。
- 不允許：轉售、再散布、修改、逆向工程後發布衍生版本、商業使用。
- 不提供原始碼，也不提供編譯／二次開發支援。
- 公開倉庫可見不代表開源。

完整條款見 [LICENSE](LICENSE)。

## 第三方元件

韌體包含以下開源元件，它們分別遵循自己的授權條款：

| 元件 | 授權 |
| --- | --- |
| [LVGL](https://github.com/lvgl/lvgl) 8.4.0 | MIT |
| [Arduino_GFX](https://github.com/moononournation/Arduino_GFX) 1.7.0 | BSD |
| [Button2](https://github.com/LennartHennigs/Button2) 2.7.0 | MIT |
| [ESP32 Arduino Core](https://github.com/espressif/arduino-esp32) 3.1.1 | LGPL-2.1 |
| [ESP-IDF](https://github.com/espressif/esp-idf) | Apache-2.0 |

軟片模擬圖示字形取自 Fujifilm 官方手冊，著作權歸 FUJIFILM Corporation 所有，僅用於相容性標識。若權利人要求，會立即移除相關資源。

## 免責聲明

- FUJIFILM 是 FUJIFILM Corporation 的商標。
- 本專案為非官方 DIY 專案，與 FUJIFILM 無隸屬、合作或背書關係。
- 使用非官方 USB Host 裝置可能影響相機保固；使用風險自負。
- 韌體按「現狀」提供，不提供任何明示或暗示擔保。
