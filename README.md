# embedded-system---esp32

ESP32 嵌入式系統課程作品集，涵蓋按鈕、燈號、伺服馬達、顯示器與網頁互動。

## 專案導覽與使用方式

`01/` 至 `06/` 各自包含 Arduino sketch 與接線設計等作業資料。後段範例使用 Wi-Fi、天氣資料、OLED、HTTP 與 WebSocket。

使用 Arduino IDE 開啟各作業的 `.ino`，選擇對應 ESP32 開發板，再依程式 `#include` 安裝函式庫。範例可見 ESP32Servo、ArduinoJson、U8g2、ESPAsyncWebServer 與 WebSocketsServer，部分作業另引用 `switch.h`。

先依 `.fzz` 接線，再核對每個 sketch 的腳位及網路參數。第六份作業的 `data/www/` 為裝置網頁素材，需配合 SPIFFS 資料上傳。每份作業的函式庫版本與實際接線仍需在硬體上驗證。

## 既有專案說明

嵌入式系統課程作品集

## 文件依據

本文件依公開主分支的目錄、既有文件與可讀取原始碼整理。上述指令與操作流程尚待實際環境驗證。

[GitHub 專案](https://github.com/southdog0311/embedded-system---esp32)
