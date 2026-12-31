# 🎨 Templates

Template = video ka look. 12 tayyar hain, aur aap apna bhi bana sakte ho.

Aap bas Claude ko batao, misaal: **"T12 jaisa, par map nahi aur captions poori"**. Neeche ki commands Claude chalata hai, phir `--still` se dikhata hai.

## Kaunsa template kab

| ID | Look | Captions (default) | Kab |
|---|---|---|---|
| T01 | Raw room + white captions | full | sab se safe, har source |
| T02 | Yellow word-pop captions | full (word pop) | tez / dramatic baat-cheet |
| T03 | Black-box captions | full | roshan / safed room |
| T04 | Case-file side panel | keywords | jab charge / date / agency pakke hon |
| T05 | Security-cam REC + clock | none | ceiling / CCTV angle |
| T06 | Desktop media-player window | keywords | "files dekh rahe hain" feel |
| T07 | Cinematic letterbox | keywords | purani / cold-case tapes |
| T08 | Red glowing frame | full (word pop) | strong branding |
| T09 | Shorts 9:16 | full (word pop) | clips (`--preview` ke saath) |
| T10 | Evidence marks: red circle / arrow + photo cards | keywords | jab dikhane wali cheezein hon (haath, phone, evidence) |
| T11 | Map intro + CASE DETAILS cards | keywords | jagah / background wale cases |
| T12 | Investigation desk (sab kuch, red frame) | keywords | top videos, zyada mehnat |

- Har template ka folder: `studio/templates/<ID>-<naam>/template.json` (+ `preview.jpg`)
- List dekhna: `python3 studio/tools/templates.py`
- Previews dobara banana: `python3 studio/tools/templates.py --previews <project>`

## Captions 3 qisam ki hain

| Qisam | Kya dikhta hai |
|---|---|
| `full` | Poori baat neeche likhi aati hai |
| `keywords` | Sirf khaas lafz (MURDER, LAWYER, B*TCH…) bare bold typewriter mein. Sound effect nahi |
| `none` | Koi caption nahi |

- Badalna: `build.py <p> --template T04 --captions full|keywords|none`
- Is case ke khaas lafz edit.json mein: `"keywords": ["trunk", "surveillance"]`

## T10, T11, T12 ki extra cheezein

Ye `edit.json` se aati hain: `marks`, `photos`, `map`, `case_cards`. Tareeqa `studio/CLAUDE.md` mein hai.

B-roll mein sirf stills: map, photos, isi video ke frames. Bodycam ya news footage kabhi nahi.

## Cheezein on / off karna

**Sirf is video ke liye** (template wahi rehta hai):

```bash
build.py <p> --template T04 --with map,marks              # extra element ON
build.py <p> --template T12 --without photos,hook          # element OFF (marks, photos, map, casecards, hook, cards)
build.py <p> --template T07 --captions full                # full | keywords | none
```

**Hamesha ke liye:** pehle template ki copy banao, phir copy badlo. Asli T01-T12 ko mat badlo, kyunke update mein woh badal jate hain.

```bash
templates.py --copy T12 S01 "Mera desk"                    # copy
templates.py --features S01 +map +marks -photos -casecards  # elements on/off (nohook / nocards bhi)
templates.py --set S01 caption.mode=full caption.hl=FF3B30 caption.size=64 chrome=letterbox chrome_opts.label="FULL TAPE"
templates.py --show S01                                    # poori settings
templates.py --delete S01
```

## Apna template banana (S01, S02 …)

T01 copy karo, phir `studio/templates/S01-mera/template.json` badlo:

```json
{"name": "Mera look", "about": "kab use karna",
 "size": [1920, 1080],
 "bg": "blur",                       "bg_color": "0B0B0D",
 "box": [x, y, w, h],                "grade": "eq=saturation=0.9",
 "chrome": "none | casefile | desktop | securitycam | letterbox | frame | vertical_band",
 "features": ["marks", "photos", "map", "casecards"],   // optional (T10-T12)
 "chrome_opts": {"accent": "E10600", "label": "...", "title": "...", "cam": "...", "watermark": "..."},
 "caption": {"mode": "chunk | pop | keywords | none", "kw_size": 112, "kw_y": 0.28, "kw_gap": 12, "font": "sans | bold | serif | mono", "size": 58, "color": "FFFFFF",
             "hl": "FFD400", "outline": 4, "box": false, "y": 0.92, "words": 6, "upper": false},
 "hook": {"font": "bold", "size": 104, "color": "FFFFFF", "accent": "E10600", "y": 0.16},
 "card": {"font": "bold", "size": 120, "accent": "E10600", "label": "CHAPTER", "min": 3.0},
 "clock": false}
```

- Sirf woh likho jo badalna hai. Baqi default rehta hai.
- Check karna: `build.py <project> --template S01 --still 600`
- **Qaida:** sirf interview room ki footage. Bodycam ya B-roll ki jagah nahi hai.
