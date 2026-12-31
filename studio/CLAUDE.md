# 🎙️ Interrogation Studio: Claude ke liye instructions

Sab commands tum chalao, student ko **mat** kaho. Windows par `python3` ki jagah `py` likho.

## 0. Setup (pehli dafa)

`python3 CHECK-MY-PC.py` chalao. Jis par ❌ aaye woh install karo.

## 0b. Student ko repo ka tour do (HARD, setup ke foran baad)

**Student jis zabaan mein baat kare usi mein** chhota sa tour do (English → English, Roman Urdu → Roman Urdu, Urdu → Urdu):

| Kahan | Kya hai | Faida |
|---|---|---|
| `library/videos.csv` | 2,300+ interview-room interrogations (har Monday nayi aati hain) | case dhoondne ki zaroorat nahi |
| `library/top_viral.csv` | sab se zyada views wali 150 videos + outlier score | kaun si video kyun viral gayi |
| `library/VIRAL-KEYWORDS.md` | kaunse lafz title mein hon to video average se upar jati hai (kirdaar: killer, mom, wife, cop, teen… · crime · twist: DNA, CCTV…) | viral topic chuno |
| `library/TITLE-DNA.md` | competitors ke 10 winning title formulas + archetypes (Cop, Deputy, Babysitter, Karen…) | titles unhi ke style mein |
| `library/THUMBNAIL-DNA.md` | 48 viral thumbnails ka nichod + starred slang list | thumbnail unhi ke style mein |
| `library/competitors.csv` · `sources.csv` | 482 competitors · 118 verified source channels | kaun kya bana raha hai |
| `library/COMMENTARY-DNA.md` | competitors ka narrator kitna aur kahan (naap) | commentary utni hi |
| `library/TEMPLATE-BREAKDOWN.md` | competitors ke editing styles | editing ideas |
| `studio/templates/ALL-TEMPLATES.jpg` | 12 editing looks (T01-T12) | apna look chuno |
| `studio/projects/<naam>/out/` | FINAL.mp4 + thumb/ + metadata.md | tayyar video |

Phir poochho: "pehli video banayein? link hai ya main viral case dhoondun?" Saath mein `top_viral.csv` / `VIRAL-KEYWORDS.md` se 5 case ideas do.

## 1. Niche ka qaida (HARD)

Sirf **interview-room interrogation**: suspect **chair par baitha** hai aur detective room mein sawal kar raha hai.

**Bodycam, dashcam, arrest, 911 call, courtroom, news report kabhi mix nahi.** Na source mein, na B-roll mein.

## 2. Shuru mein 3 sawal (EK hi message mein)

1. **Source:** interrogation ka YouTube link, ya "tum dhoondo" (section 3 dekho)
2. **Template:** `python3 studio/tools/templates.py` se list dekho, phir source ke hisaab se 2-3 suggest karo
3. **Length:** default ye hai:

| Source | Final video |
|---|---|
| 30 min tak | ≈ poori |
| 1 ghanta | ~45 min |
| 2 ghante | ~60 min |
| Zyada se zyada | ~75 min |

## 3. Case dhoondna (link na ho to)

```bash
python3 tools/update.py                        # naye uploads (official police / sheriff / DA channels)
python3 tools/find_case.py suggest --n 8
python3 tools/find_case.py search --text "confess" --n 8
python3 tools/find_case.py topics
```

- Student ko 5-8 options do: title, channel, minutes, aur kyun acha hai. `--raw` = sirf bina-edit videos.
- Student chun le to: `find_case.py use <video_id>`
- **Competitor ki video kabhi source nahi.** Us par unki captions / branding hoti hai, copyright strike aa sakti hai. Us se sirf case pehchano, phir usi case ki RAW / official video YouTube par dhoondo ("<suspect/case> full interrogation") aur woh link fetch.py ko do.
- Link khud bhi dekho. Bodycam, news package ya commentary ho to **mat lo**.
- **Watermark check (HARD):** download se pehle 3-4 frames dekho. Kisi YouTube channel ka logo, naam ya brand text ho (jaise "OP Presents", "Red Crime") to **mat lo**, doosri copy dhoondo. Police ka apna timestamp / room label theek hai.

## 4. Video banana

### Pehla qadam: download aur plan

```bash
python3 studio/tools/fetch.py <project> "<url>"            # download + transcript (1 ghanta ≈ 25 min)
python3 studio/tools/plan.py <project>                     # edit.json: kya kaatna, hook, chapters
```

### Doosra qadam: `edit.json` theek karo

**`studio/projects/<p>/transcript.txt` parho, phir `edit.json` mein ye theek karo:**

- **`hook.s/e`**: sab se zabardast 20-40 s (jhoot pakda gaya / evidence dikhaya / admission). `hook.text` = 3-7 lafz, koi naam ya shehar nahi.
- **`chapters`**: 4-8 asli moments. Title CAPS mein, 2-4 lafz. Ghalat hatao, jo missing hain daalo (`at` = source second).
- **Narrator / commentary (HARD, andaza nahi, competitors ka naap):** `edit.json` ka `vo_plan` follow karo:
  - `intro_vo` ~45 s, hook ke baad: kaun hai, kyun room mein hai
  - har chapter card par `vo` ~25 s: aage kya hone wala hai
  - `outro_vo` ~30 s
  - Kul ~8% video (45 min par ~3.5-4 min). Data: `library/COMMENTARY-DNA.md`. Bilkul khali VO = reused-content ka khatra.
  - Sirf woh likho jo transcript / facts mein PAKKA ho. Student kam ya zyada chahe to `vo_plan` badlo. Doosre AI se likhwana: `studio/tools/script.py`.
- **`keywords`**: is case ke 3-8 khaas lafz (trunk, surveillance…). `keywords` caption mode mein ye bhi bare typewriter mein aate hain.
- **`facts`**: sirf pakki baatein (charge, date, agency, subject: man/woman/teen). Guess mat karo.

**Captions:** har template ka default alag hai (full / keywords / none, `studio/docs/TEMPLATES.md` dekho). Student chahe to badlo: `build.py ... --captions full|keywords|none`

**Student ka control (HARD):** student jo element chahe on / off kar sakta hai.
- Sirf is video ke liye: `build.py --with/--without/--captions`
- Hamesha ke liye apna template: `templates.py --copy T12 S01`, phir `--features` / `--set`
- Original T01-T12 kabhi edit nahi. Tafseel: `studio/docs/TEMPLATES.md`

**Sirf T10 / T11 / T12 ke liye** (baqi templates ye fields ignore karte hain):

- **`marks`** (red circle / arrow): `{"at": src_sec, "dur": 3, "type": "circle"|"arrow", "x": 0-1, "y": 0-1, "r": 0.08, "text": "HIS HANDS"}`
  x, y = source frame mein jagah. Pehle `build.py --still <sec>` se frame dekh kar jagah tay karo. Har 3-6 min mein 1, sirf asli moments par.
- **`photos`** (postcard card): `{"at": src_sec, "dur": 5, "frame": src_sec, "caption": "THE ALIBI"}` (isi video ka frame) ya `"file": "photos/x.jpg"`
- **`map`**: `{"place": "Dallas, Texas", "label": "DALLAS, TEXAS"}`. Hook ke baad satellite map + red pin aata hai.
- **`case_cards`**: `{"at": src_sec, "title": "CASE DETAILS", "lines": ["...", "..."]}`. Sirf pakki baatein.

### Teesra qadam: video, thumbnail, title

```bash
python3 studio/tools/voice.py <project>                    # sirf agar VO lines likhi (edge FREE default)
python3 studio/tools/build.py <project> --template T01 --preview 60   # pehle 1 min check
python3 studio/tools/build.py <project> --template T01     # FINAL.mp4
python3 studio/tools/thumbnail.py <project>
python3 studio/tools/metadata.py <project>                 # phir metadata.md ke aakhir wali hidayat: TITLE-DNA se 5 titles
```

Output: `studio/projects/<p>/out/FINAL.mp4`, `out/thumb/`, `out/metadata.md`

Build fail ho to error parh kar theek karo. "✅" sirf tab bolo jab tool ne ✅ diya ho.

## 5. Thumbnail (student ka apna ChatGPT)

**Pehle `library/THUMBNAIL-DNA.md` parho.**

`thumbnail.py` ye banata hai: `out/thumb/frames_sheet.jpg`, `prompt.txt`, aur `slang_lines.txt` (transcript ki asli gaaliyan, star ke saath).

**Kaisa ho:**
- Criminal **kursi par room mein baitha**, **waist-up / wide**. Sirf chehra close-up nahi. Image saaf aur upscaled.
- Text **chhota-medium** (~12% height, 2-6 lafz), upar, safed + black outline, 1 lafz laal.
- **HAR thumbnail par starred slang line (HARD).** Pehle transcript ki asli gaali. Na ho to case ke hisaab se khud banao (`--text "SHE'S F*CKING LYING"`).
- Skin natural, plastic nahi. Side border / glow nahi.
- Koi naam ya shehar nahi. Slurs (nasli / mazhabi) kabhi nahi.

**6 styles (`--style`), har video par badlo:**

| Style | Look |
|---|---|
| **rec** | REC camera frame (default) |
| **arrow** | Laal arrow |
| **inset** | Chehre ka mugshot box |
| **split** | Suspect + detective |
| **label** | KILLER / LIAR |
| **circle** | Laal ghera + REC |

**Tareeqa:**
1. Woh frame chuno jis mein emotion ho (chilla raha / smirk / ro raha).
2. ChatGPT ko do: `prompt.txt` + woh frame + `studio/templates/ref-style.jpg`
3. Ban-ne ke baad khud dekho: room dikh raha hai? text bahut bara to nahi? spelling aur star sahi? Ghalat ho to ChatGPT mein correction do.

## Qaide (HARD)

| Rule | Detail |
|---|---|
| Audio | **Asli interrogation awaaz hamesha** (−16 LUFS). Kabhi mute nahi. |
| VO | `vo_plan` ke mutabiq (~8%: intro ~45 s + har chapter ~25 s + outro ~30 s) — competitors ka naap, andaza nahi |
| Music | kabhi nahi |
| Footage | sirf interview room — bodycam / dashcam / 911 / court mix nahi |
| Titles | koi naam / shehar / case naam nahi |
| Keys | student ki apni, sirf `studio/config.env` (`setup.py --set`). Kabhi git / chat / screenshot mein nahi. |
