# FUJIFILMtopLCD

![](https://raw.githubusercontent.com/HDB-Studio/FUJIFILMtopLCD/refs/heads/main/LOGO.png)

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
- 錄影：PTP 偵測拍照 / 錄影模式；錄影模式下長按 BOOT 開始 / 停止，曝光頁顯示紅色 `REC` 呼吸指示
- 背部 RGB 燈：開機階段與連線狀態指示
- BOOT 鍵：單擊切換頁面，長按開始 / 停止錄影
- LVGL 8.4 圖形介面，固定 172×320 直向
- 非阻塞 USB / PTP 狀態機，不阻塞 UI
- 除錄影開始 / 停止外，不修改相機設定

## 頁面

| 頁面 | 內容 |
| --- | --- |
| 等待 | 開機或斷線時顯示，提示連接相機與目前連線階段 |
| 連接 | 連接成功後顯示相機型號 3 秒，再進入曝光頁 |
| 曝光 | 光圈、快門、ISO、曝光補償、軟片模擬、拍照/錄影模式、拍攝模式、連線狀態 |
| 資訊 | 型號、序號、韌體版本、鏈路狀態、支援屬性、USB 端點、事務計數、錯誤碼 |
| 設定 | 版本、開發者、GitHub 網址（循環滾動）、背光亮度、輪詢間隔、按鍵說明 |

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
5. 錄影控制需要相機在錄影模式；若錄影命令被拒絕，將連接模式改為 `USB MOVIE SHOOTING AUTO` 或 `USB MOVIE SHOOTING FIXED`。

## 燒錄

Release 只提供一個完整映像檔：

- `FUJIFILMtopLCD-v0.1.0-full.bin`：16 MB 完整映像檔，包含 bootloader、分區表與應用程式。

### 完整映像檔（0x0）

```bash
esptool.py --chip esp32s3 -p COM5 -b 921600 write_flash \
  --flash_mode qio --flash_freq 80m --flash_size 16MB \
  0x0 FUJIFILMtopLCD-v0.1.0-full.bin
```

Windows 也可以使用 Espressif Flash Download Tool：選擇 ESP32-S3、16MB Flash，把完整映像檔寫到 `0x0`。

燒錄完成後按一次 RESET。正常啟動時，背部 RGB 燈會依次顯示白、藍、青、綠、琥珀，然後進入連線狀態。

## 使用

### BOOT 鍵

- 單擊：曝光 → 資訊 → 設定 → 循環。
- 長按：在錄影模式下開始 / 停止錄影（畫面會顯示紅色 `REC`）。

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

### v0.1.0 Beta 20（2026-12-11）

- 新增板載電池電量檢測（`BAT_ADC` = GPIO1，分壓 1/3）
- 曝光頁頂欄右側顯示電量百分比：>50% 綠、20–50% 琥珀、≤20% 紅，無電池顯示 `--%`
- 每 2 秒取樣一次；插 USB 充電時讀數會偏高
- 其餘功能同 Beta 19

### v0.1.0 Beta 19（2026-12-11）

- 新增 USB 偵錯日誌：裝置數量變化、非富士裝置的 VID/PID
- 其餘功能同 Beta 18

### v0.1.0 Beta 18（2026-12-11）

- 修正偵錯日誌只寫入一行就中斷：先設定 10 秒看門狗再掛載 SD
- ESP-IDF 日誌改為佇列緩衝，由主迴圈寫入 SD，避免跨任務同時存取檔案系統
- 加入開機階段標記（display / ui / usb / ptp / setup）與每 5 秒 `alive` 心跳
- 其餘功能同 Beta 17

### v0.1.0 Beta 17（2026-12-11）

- 偵錯模式改為擷取全部日誌：
  - 固件 `LOG_E/W/I/D`（含 PTP 十六進位 dump）
  - ESP-IDF / Arduino 核心日誌（USB Host、檔案系統等）
  - LVGL `WARN` / `ERROR` 日誌
- 所有日誌同時寫入 microSD 與螢幕黑底白字覆蓋層
- 其餘功能同 Beta 16

### v0.1.0 Beta 16（2026-12-11）

- 進入偵錯模式的長按時間改為 3 秒；已連接相機時仍是 600ms 錄影切換
- 長按超過 600ms 彈出提示框：顯示 SD Card 是否可用、進度條與放開取消
- 偵錯重啟後，畫面上層顯示黑底白字日誌（原 UI 仍在底層正常加載）
- 等待頁顯示 `DEBUG MODE / SD LOG` 或 `SD FAIL`
- 其餘功能同 Beta 15

### v0.1.0 Beta 15（2026-12-11）

- 新增一次性偵錯模式：開機未連接相機時長按 BOOT，寫入旗標後自動重啟
- 重啟後所有日誌同時寫入 microSD `/fuji_debug.log`，等待頁顯示 `DEBUG MODE / SD LOG`
- 該模式只生效一次，之後直接重啟會回到正常模式
- 日誌加入開機後毫秒時間戳；偵錯模式下也會輸出 `LOG_D` 等級
- 其餘功能同 Beta 14

### v0.1.0 Beta 14（2026-12-06）

- 背光固定 100%，不再以 80% 啟動
- 設定頁同步顯示背光 100%
- 其餘功能同 Beta 13

### v0.1.0 Beta 13（2026-12-06）

- 恢復 Movie 頁自訂排版：計時、ISO、快門、光圈/EV、剩餘時間的位置與大小
- 保留 9px 紅色錄影外框
- 相機型號列與底部狀態列維持 9px 內縮，避免被外框壓住
- 其餘功能同 Beta 12

### v0.1.0 Beta 12（2026-12-06）

- Movie 頁錄影紅框由 3px 加粗為 9px，內容整體內縮 9px
- Movie 頁參數改為三行排列（ISO/快門、光圈/EV、剩餘時間），粗邊框下也不擁擠
- 紅框改為貼齊螢幕四邊的圓角框
- 其餘功能同 Beta 11

### v0.1.0 Beta 11（2026-12-06）

- Movie 頁改為固定座標排版，元件不再重疊
- 錄影中紅色外框由 2px 加粗為 3px
- 其餘功能同 Beta 10

### v0.1.0 Beta 10（2026-12-06）

- 拍照頁剩餘張數改為兩行顯示：上方 `SHOTS`、下方數字
- 五位數張數不再擠壓或超出螢幕
- 拍照頁底部第二行整體更寬鬆
- 其餘功能同 Beta 9

### v0.1.0 Beta 9（2026-12-06）

- 設定頁新增「提出議題」二維碼，掃描後開啟 `https://github.com/HDB-Studio/FUJIFILMtopLCD/issues`
- 啟用 LVGL QR code 支援
- 設定頁文字微調，為二維碼留出空間
- 其餘功能同 Beta 8

### v0.1.0 Beta 8（2026-12-06）

- Movie 頁改為簡潔錄影儀表盤
- 錄影中頁面外框變紅色，待機時為深灰
- 拍照頁原本的 `MODE` 標籤改為顯示 `SHOTS` 剩餘拍攝張數（PTP `0xD229`）
- 其餘功能同 Beta 7

### v0.1.0 Beta 7（2026-12-06）

- 曝光模式字母顏色：`P` 藍、`A` 青、`S` 紅、`M` 琥珀、`AUTO` 綠
- 曝光頁與 Movie 頁同步
- 其餘功能同 Beta 6

### v0.1.0 Beta 6（2026-12-06）

- 資訊頁新增錯誤註釋框：有 PTP 錯誤或連線錯誤時，頁面底部自動顯示錯誤碼與中文說明
- 無錯誤時註釋框自動隱藏
- 支援一般錯誤、Session 未開啟、操作 / 參數 / 屬性不支援、相機忙碌、逾時等常見 PTP 錯誤
- 其餘功能同 Beta 5

### v0.1.0 Beta 5（2026-12-06）

- A / M / P / S / AUTO 字母改為彩色顯示（P 綠、A 藍、S 琥珀、M 紅、AUTO 青）
- 新增完整錄影專用介面：PTP 判定錄影模式時自動切換
  - 大字 `READY` / 錄影計時
  - `MOVIE` / `REC` 狀態徽章
  - ISO、快門、光圈、EV、`LEFT` 剩餘錄影時間
  - 膠片圖示、模式字母、MODE 標題
- 新增 PTP `0xD22A` 剩餘錄影時間讀取
- 長按 BOOT 錄影時自動切回 Movie 頁面
- 其餘功能同 Beta 4

### v0.1.0 Beta 4（2026-12-06）

- 曝光頁膠片與 `MODE` 之間改為顯示 **A / M / P / S / AUTO** 曝光模式
- `MODE` 保留為右側標題，兩側使用深灰分隔線
- 錄影模式時右上角顯示琥珀色 `MOVIE`，開始錄影後變紅色呼吸 `REC`
- 其餘功能同 Beta 3

### v0.1.0 Beta 3（2026-12-06）

- 新增開機動畫：黑→白、相機正面、視角上移、肩屏推近、LOGO 淡入
- 新增等待連線畫面，依 USB/PTP 階段顯示提示
- 連線成功後顯示相機型號 3 秒，再進入曝光頁
- 資訊頁與設定頁支援中文（Noto Sans TC 子集字型）
- 設定頁新增版本、開發者、GitHub 網址循環滾動
- 膠片圖示顯示時不再顯示英文縮寫
- 新增錄影控制：錄影模式下長按 BOOT 開始 / 停止，曝光頁顯示 `REC`
- 新增 PTP 拍照 / 錄影模式偵測，膠片與 MODE 之間顯示模式，深灰線分隔
- 開機動畫期間並行完成 USB/PTP 初始化與頁面資料預載
- 修正 `task_wdt` 重複初始化錯誤（同 Beta 2）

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
