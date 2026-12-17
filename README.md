# EcoGuard AI 智慧居家節能巡檢機器人

> Google Edge AI × Gemma 4 E2B × AMB82-Mini

**開發狀態：計畫構想／尚未完成實體測試**

![AI-generated robot concept](assets/robot-concept.png)

*AI 合成成品概念圖，非實際製作照片。*

## 專題簡介

EcoGuard AI 是一款雙輪居家節能巡檢機器人，針對忘記關燈、關風扇造成的能源浪費，使用攝影機與 AI 分析設備狀態，自主執行受限場域的巡檢，並透過語音及 App 回報疑似浪費電力的設備。

完整計畫書：[PROPOSAL.md](PROPOSAL.md)

## 主要功能

- 單一房間固定巡檢點的自主移動與避障。
- 桌燈亮滅辨識與風扇多幀影像判斷。
- ON / OFF / UNKNOWN 三態報告，避免將不確定結果當成確認。
- 依額定功率、預計浪費時間及自訂費率估算電費。
- Edge AI App 操作與直接語音互動（分階段實作）。
- 本地安全停止與 SD 卡音效回報。

## 系統架構

![System architecture](assets/architecture.svg)

手機端 Gemma 負責推論與任務規劃，AMB82-Mini 負責即時控制；Wi-Fi HTTP/JSON 為預定通訊介面。

## 硬體規劃

| 元件 | 用途 |
|---|---|
| AMB82-Mini + Camera | 控制、影像擷取 |
| IR 距離感測器 | 避障 |
| IMU | 傾斜偵測 |
| 雙通道馬達驅動器、DC 馬達 ×2、底盤 | 移動 |
| 麥克風、喇叭及相容音訊電路 | 語音互動 |
| SD card | 預錄音效 |
| 適當電源與緊急停止裝置 | 供電及保護 |

外接模組型號、腳位與電源規格待硬體確認。

## 操作情境（預期展示）

1. 使用者說：「幫我檢查房間有沒有電器忘記關。」
2. AI 建立巡檢清單，AMB82-Mini 依指定巡檢點移動。
3. 擷取影像，分析桌燈及風扇狀態。
4. 回報：「桌燈仍亮著，風扇狀態待確認。」
5. 顯示估算耗電與電費，提醒使用者自行關閉設備。

## 節能計算示例

假設 10 W 桌燈與 45 W 風扇每日多開 4 小時、每月 30 天，費率自訂為 NT$3/kWh：

`(10 + 45) × 4 × 30 / 1000 = 6.6 kWh/月`

`6.6 × 3 = NT$19.8/月`

以上是假設情境，不是實測或官方電價。

## 開發進度

- [x] 專題構想、計畫書與概念圖
- [ ] AMB82-Mini 硬體測試
- [ ] Wi-Fi API 與馬達安全控制
- [ ] Gemma 影像分析
- [ ] 語音互動及巡檢報告
- [ ] 實測與成果展示

## 參考

- [老師的 GitHub 範例](https://github.com/rkuo2000/AI-plush-giraffe)
- [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery)
- [Ameba Arduino Pro2 SDK](https://github.com/Ameba-AIoT/ameba-arduino-pro2)
