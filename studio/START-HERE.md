# ▶️ Yahan se shuru karo

Ye folder Claude Code mein kholo, phir likho:

1. **setup karo**
   Claude aap ka PC check karega aur jo cheez nahi hai woh install karega (ffmpeg, yt-dlp, faster-whisper, edge-tts, Pillow).
2. **interrogation video banao**
   Claude poochega: video ka link (ya "tum dhoondo"), template, aur length.

Pehli video se pehle `studio/templates/ALL-TEMPLATES.jpg` kholo aur dekho kaunsa look pasand hai.

Cases ki list `library/` folder mein hai. Naye links chahiye to Claude se kaho, woh `python3 tools/update.py` chala dega.

## Awaaz aur script

- **Awaaz:** free wali (edge) pehle se lagi hai. AI33 Pro ki awaaz chahiye to ai33.pro se API Key aur Voice ID lo, phir Claude ko do.
- **Script:** Claude khud likhta hai. DeepSeek se likhwani ho to apni OpenRouter ya DeepSeek key Claude ko do.

## Kitna waqt lagta hai

| Kaam | Waqt (12-core Mac par) |
|---|---|
| 1 ghante ki video download + transcript | ~25-30 min |
| 45 min ki final video banana | ~15 min |
| 1 min ka preview | ~1 min |

## Masla aaye to

Error Claude ko dikhao, woh theek karega. License ka masla ho to teacher se baat karo.
