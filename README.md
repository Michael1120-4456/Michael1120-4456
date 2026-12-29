# 李麥克 (Michael)｜Smart Home & Open Source

智慧家庭與開源開發，專注米家生態與 Home Assistant 的開源工具與面板模板。  
Smart home & open source — building open-source tools and dashboard templates for Mijia (Mi Home) and Home Assistant.

## 專案 / Projects

| 倉庫 / Repository | 說明 / Description | 授權 / License |
|---|---|---|
| [mijia-mibuddy](https://github.com/Michael1120-4456/mijia-mibuddy) | **MiBuddy 米家智能管家**：內建開源工具 `mivibe`，米家 App 掃碼授權後以中文對話控制設備、讀取溫濕度、執行場景、建立定時與條件自動化。憑證僅存本機，不收帳號密碼，不含內網穿透。<br>**MiBuddy**: Chinese natural-language control of Mijia devices after QR-code authorization in the Mi Home app. Read sensors, run scenes, create scheduled and conditional automations. Credentials stay local; no account passwords, no tunneling. | GPL-3.0-or-later |
| [bha-panel-template](https://github.com/Michael1120-4456/bha-panel-template) | **BHA 面板模板**：深色唯讀 Home Assistant 儀表板模板（iframe / Lovelace）。<br>**BHA Template**: dark read-only Home Assistant dashboard template (iframe / Lovelace). | MIT |

## 上游與出處 / Attribution

- `mijia-mibuddy` 程式本體來自開源專案 [ZZX-Cui/zzx-mijia-app-cli](https://github.com/ZZX-Cui/zzx-mijia-app-cli)（`mivibe`，GPL-3.0-or-later）。  
  Program base from `ZZX-Cui/zzx-mijia-app-cli` (`mivibe`, GPL-3.0-or-later).
- 底層協定來自 `@eyaeya/xgg-core`（GPL-3.0-or-later）。  
  Underlying protocol from `@eyaeya/xgg-core` (GPL-3.0-or-later).
- 來源與授權已於包內 `LICENSE` 與 `THIRD_PARTY.md` 如實保留。  
  Sources and licenses are preserved in `LICENSE` and `THIRD_PARTY.md`.

> 公開資料不含本地環境、設備標識、內網位址、憑證或電子郵件。  
> No local environment details, device identifiers, internal addresses, credentials or email addresses are published.
