# RaspberryPi Smart Hanger｜IoT 智能衣架

以 Raspberry Pi 3 搭配 DHT11 溫濕度感測器，即時監測衣物的乾燥狀態；資料透過 TCP + TLS 加密傳輸到伺服器，判斷衣物已乾時，以 LINE Notify 主動推播通知使用者收衣服。

An IoT clothes-drying monitor built on Raspberry Pi 3 and a DHT11 temperature/humidity sensor. Sensor readings are sent to a server over TCP with TLS encryption, and a LINE Notify message is pushed when the clothes are dry.

## 系統架構 Architecture

```
[DHT11 溫濕度感測器] → [Raspberry Pi 3：IC_IOT_Client]
                              │  TCP + TLS 加密傳輸
                              ▼
                       [IC_IOT_Server：判斷乾燥狀態]
                              │  達到乾燥條件
                              ▼
                       [LINE Notify 推播通知]
```

## 專案結構 Structure

| 資料夾 | 說明 |
|---|---|
| `IC_IOT_Client/` | 執行於 Raspberry Pi，讀取 DHT11 感測資料並以 TLS 加密傳送 |
| `IC_IOT_Server/` | 接收感測資料、判斷衣物是否已乾，並觸發 LINE Notify 通知 |

## 使用技術 Tech Stack

- Raspberry Pi 3
- DHT11 溫濕度感測器
- Python
- TCP／TLS
- LINE Notify

## 未來規劃 Roadmap

此專案未來有機會持續優化開發，規劃方向如下：

- [ ] **更換通知服務**：LINE Notify 已於 2025 年 3 月停止服務，改用 LINE Messaging API 或 Telegram Bot 推播。
- [ ] **歷史資料與趨勢圖**：將溫濕度資料存入時序資料庫，提供儀表板查看乾燥過程的變化趨勢。
- [ ] **乾燥時間預估**：依歷史資料與當下溫濕度，預估衣物完全乾燥所需時間。
- [ ] **異常告警**：感測器斷線或數值異常時主動通知，提升系統可靠度。
- [ ] **多點監測**：支援多支衣架與多個感測器同時監測。

## 備註 Note

此為大學課程專案作品。
