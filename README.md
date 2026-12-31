# 🎙️ Interrogation Studio

Police interrogation ki lambi video do, YouTube ke liye tayyar video lo.

Aap sirf Claude se baat karte ho. Commands Claude khud chalata hai.

![12 templates](studio/templates/ALL-TEMPLATES.jpg)

## Aap ko kya milta hai

- Poori video, asli awaaz aur captions ke saath
- Shuru mein sab se zabardast scene (hook)
- Chapter cards
- Thumbnail ke liye frames aur prompt
- Title aur description

## Shuru kaise karein

1. Is folder ko **Claude Code** mein kholo.
2. Likho: **setup karo**
3. Likho: **interrogation video banao**

Claude aap se 3 cheezein poochega:

1. **Video ka link** (link nahi hai to likho "tum dhoondo")
2. **Template**, yani video ka look
3. **Length**, yani video kitni lambi ho

Baqi kaam Claude karta hai.

## Video kahan milegi

Sab kuch `studio/projects/<naam>/out/` mein aata hai:

| File | Kya hai |
|---|---|
| `FINAL.mp4` | Tayyar video |
| `thumb/` | Thumbnail ke frames aur prompt |
| `metadata.md` | Title aur description |

## Awaaz (voice-over)

Free awaaz pehle se lagi hui hai. Kisi key ki zaroorat nahi.

Behtar awaaz chahiye to [ai33.pro](https://ai33.pro) se apni **API Key** aur **Voice ID** lo, phir Claude se kaho: **meri AI33 awaaz laga do**.

## Folders

| Folder | Kya hai |
|---|---|
| `library/` | 2,400+ interrogation videos ki list, viral titles aur thumbnails ki tips |
| `niche/` | Is niche ki playbook |
| `studio/` | Video banane ke tools aur 12 templates |
| `tools/` | Naye cases dhoondne ke tools |

## Zaroori qaide

- ✅ Sirf interview room ki video, jahan suspect room mein baitha ho
- ❌ Bodycam, dashcam, 911 call ya court ki video nahi
- ❌ Music nahi, aur asli awaaz kabhi mute nahi
- ❌ Title mein kisi ka naam, shehar ya case ka naam nahi
- 🔑 API keys sirf `studio/config.env` mein rakho. Kabhi kisi ko mat bhejo aur kahin upload mat karo.

## Masla aaye to

Error Claude ko dikhao, woh theek karne mein madad karega.

Zyada tafseel: [START-HERE](studio/START-HERE.md) · [Templates](studio/docs/TEMPLATES.md) · [Updates](UPDATES.md)
