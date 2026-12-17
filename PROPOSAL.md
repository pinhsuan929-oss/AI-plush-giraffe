# Agentic Robot Proposal: EcoGuard AI + Gemma + AMB82-Mini

**Project:** EcoGuard AI — 智慧居家節能巡檢機器人  
**Controller:** AMB82-Mini  
**AI model:** Google Edge AI Gemma 4 E2B (phone/tablet inference, subject to runtime compatibility)  
**Status:** Proposed prototype; not yet hardware-tested.

## 1. Design Concept / 設計構想

日常生活中，使用者常忘記關閉桌燈、電風扇等設備。本計畫設計雙輪巡檢機器人，在單一房間內依指定巡檢點檢查設備、回報疑似未關閉的電器並估算可避免的耗電量。採分離式代理架構：手機負責 Gemma 推論、任務規劃與工具選擇；AMB82-Mini 負責影像、音訊、IR、IMU、PWM 馬達及即時安全；Wi-Fi 傳輸資料與命令。

### Interaction A — Edge AI App

User → Phone App (text/voice) → Gemma Agent → Wi-Fi Robot API → AMB82-Mini → camera / sensors / motors / speaker. 巡檢結果回傳 App，顯示照片與估算電費。

### Interaction B — Talk Directly to Robot

User → Robot microphone → AMB82-Mini → Wi-Fi → Phone/Gemma → tool calls / TTS → AMB82-Mini → speaker / motors. 手機仍是運算核心；使用者不需直接操作手機。

## 2. RoboCar — Energy Patrol Robot

| Aspect | Edge AI App | Direct Voice |
|---|---|---|
| Main interface | Phone/tablet | Robot microphone/speaker |
| Inspection evidence | Photos and report | Spoken summary |
| Debugging | Easier | More complex |
| Natural interaction | Moderate | High |
| Development priority | Primary | Secondary |

核心功能：雙輪巡檢、IR 避障、IMU 傾斜保護、桌燈亮滅辨識、風扇連續影像判斷、語音回報、電費估算。初版採固定巡檢點與受限場域，不承諾全屋 SLAM。

## 3. AI Plush Pet — Alternative Interface

可將同一套 AI 代理系統移植至定點絨毛玩偶，提供離家前節能清單、語音提醒與照片輔助檢查；但無法自主巡檢。因此本專題選擇 RoboCar 為主要實作，Plush Pet 僅作替代方案比較，不製作第二套硬體。

| Aspect | App-controlled plush | Direct-voice plush |
|---|---|---|
| Checklist and settings | Convenient | Limited |
| Natural conversation | Moderate | High |
| Physical inspection | Fixed camera only | Fixed camera only |
| Preferred interface | Configuration | Daily reminders |

## 4. Dual-Interface Architecture

![System architecture](assets/architecture.svg)

Proposed robot tools:

```text
capture_image()
get_distance()
get_imu()
move_forward(speed, duration)
turn(angle)
stop()
play_sound(sound_id)
robot_status()
```

Phone-side tools: `analyze_appliance_state(images)`, `estimate_energy(watts,hours,rate)`, `speak(text)`, `save_report()`.

All commands must be validated against a whitelist and bounded speed/duration. HTTP JSON is the proposed first implementation; external tool calling and robot audio integration require a custom mobile bridge if the chosen Edge AI app does not expose suitable APIs.

## 5. Intelligence Distribution / 功能分工

| Function | Location |
|---|---|
| Multimodal reasoning, task planning | Phone/tablet |
| ASR / TTS (separate runtime if required) | Phone/tablet |
| Appliance judgment and cost calculation | Phone/tablet |
| Camera, microphone, SD card playback | AMB82-Mini |
| IR, IMU, motor PWM, safety interlock | AMB82-Mini |
| IR sensor, IMU, dual motor driver | External modules as required |

## 6. Low-Latency Audio and Energy Estimation

預先儲存 `start.mp3`, `warning.mp3`, `done.mp3`，用本地音效回覆狀態，再播放 TTS 詳細結果。

電器狀態分為 ON、OFF、UNKNOWN；風扇使用多張影像判斷，證據不足即標示 UNKNOWN。僅靠影像不能測量實際電功率，故初版使用設備額定功率與使用者輸入的預計浪費時間。

E(kWh) = P(W) × t(h) / 1000

Cost(NT$) = E × electricity rate

示例（假設費率 NT$3/kWh，非實際台電費率）：10 W 桌燈與 45 W 風扇每日多開 4 小時，30 天可避免 6.6 kWh，約 NT$19.8。此為估算情境，不是實測節電成果。

## 7. Agent Loop and Safety

PERCEIVE → UNDERSTAND → PLAN → ACT → VERIFY → REPORT.

使用者說「幫我檢查房間」後，代理依巡檢清單前往指定區域，拍攝、判斷設備狀態，證據不足則重新取樣；完成後停止並產生報告。

AMB82-Mini 擁有運動安全最終控制權：障礙物過近、傾倒、通訊逾時、無效命令或緊急停止時立即停車。障礙距離、速度及逾時值須經實測校正。避免樓梯及無防護落差；初版不直接控制市電或自動關閉家電。影像與音訊以本地處理為優先，錄製時提供提示。

## 8. Implementation and Evaluation

1. 建立 GitHub、完成硬體與 Wi-Fi 測試。
2. 測試馬達 PWM、IR、IMU、停止保護。
3. 整合相機與 App，完成桌燈 ON/OFF/UNKNOWN 辨識。
4. 加入風扇多幀判斷、巡檢點與電費計算。
5. 整合 Gemma 工具呼叫及直接語音（進階）。
6. 比較兩種介面之任務完成率、回覆延遲、操作步驟及辨識正確率；每種介面規劃至少 10 次測試，記錄誤判與未判定，尚無實測數據。

## 9. Final Recommendation

優先完成單房間 RoboCar 節能巡檢，App 作為主要開發及監控介面，直接語音為第二階段。進階功能（智慧插座量測、排程、完整地圖）待核心功能通過後擴充。此方案依老師 RoboCar/Plush Pet 範例延伸，實際模型相容性、硬體接線及音訊格式仍需驗證。
