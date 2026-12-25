# 用 ElevenLabs 配音

[English](elevenlabs.md)

`am video` 可以用 [ElevenLabs](https://elevenlabs.io) 朗讀旁白。沒有 key 時用系統語音，所以這一步是可選的。

## 組態

1. 在 ElevenLabs 後台建立 API key。只勾選 **Text to Speech**（語音合成）權限就夠了，`am` 不呼叫別的介面。
2. 設定環境變數，再渲染。

   ```bash
   export ELEVENLABS_API_KEY="sk_..."     # 想長期生效，就把這行寫進 ~/.zshrc
   am video draft.md                      # 有 key 就自動用 ElevenLabs
   am video draft.md --voice elevenlabs   # 沒有 key 時直接報錯
   ```

Agent 只能讀到啟動它之前已經設好的變數。想把 ElevenLabs 固定為預設配音，執行 `am config set voice elevenlabs`。

## 選聲音和模型（可選）

聲音和模型適合的語言、風格因人而異，請按自己的需求選：

| 變數 | 作用 | 不設時 |
| :--- | :--- | :--- |
| `ELEVENLABS_VOICE_ID` | 聲音。在 ElevenLabs 的聲音頁複製 ID | `7QN34D2r3hCNwbOYIeK0`（Warren） |
| `ELEVENLABS_MODEL_ID` | 模型，如 `eleven_v4_turbo`、`eleven_flash_v2_5`、`eleven_multilingual_v2` | `eleven_v4_turbo` |

以前的預設聲音 Will [將在 2026 年 12 月 31 日停用](https://elevenlabs.io/docs/help-center/product/voices/my-voices/what-are-default-voices)，Warren 是 ElevenLabs 建議的替代聲音。想要聽起來是母語的中文，請自己選中文聲音。各模型支援的語言見[模型列表](https://elevenlabs.io/docs/overview/models)。

ElevenLabs 聲音庫裡的聲音（包括 Warren）[在免費套餐下不能通過 API 使用](https://elevenlabs.io/docs/overview/capabilities/voices)，呼叫時會返回 `402 paid_plan_required`。ElevenLabs 拒絕預設聲音時，`am` 會改用系統語音為整個影片配音，並輸出一行提示。沒有系統語音時，影片只有字幕。免費套餐想用 ElevenLabs，請把 `ELEVENLABS_VOICE_ID` 設成你的套餐能用的聲音。你在這裡設定的聲音，`am` 不會替換；用 `--voice elevenlabs` 或 `am config set voice elevenlabs` 指定 ElevenLabs 時，也不會切換。

影片只記住是誰配的音，不記住你用過的參數。用 `am patch` 修改影片時，想繼續用 ElevenLabs，或在切換後換回來，請加 `--voice elevenlabs`。沒有系統語音可以接替時，修改會停下，影片保留原來的配音。

## 費用與快取

ElevenLabs 按字元計費。每句旁白只合成一次，按聲音、模型和文本快取在 `~/.answer-me-with-html/cache/tts/`。只有改過的句子，或換了聲音、模型，才會重新計費。

## 報錯

命令列的提示是英文的：

| 報錯 | 原因 |
| :--- | :--- |
| `ElevenLabs returned 401` 或 `missing_permissions` | key 不對，或沒有語音合成權限 |
| `ElevenLabs returned 402`，含 `paid_plan_required` | 你是免費套餐，而這個聲音來自聲音庫。只有自己設定了聲音，或用 `--voice elevenlabs`、組態項指定了 ElevenLabs 時，才會看到這個報錯；其他情況下 `am` 會自動改用系統語音。請換成你的套餐能用的聲音、加 `--voice system`，或升級套餐 |
| `ElevenLabs returned 402`，含 `insufficient_credits` | ElevenLabs 額度用完了；加 `--voice system`，或儲值 |
| `Cannot connect to ElevenLabs` | 60 秒內沒有回應，或沒有網路；加 `--voice off` 只出字幕 |
