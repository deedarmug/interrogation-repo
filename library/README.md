# 📚 Library

Yahan cases ki list aur viral videos ka data hai. Sab files pehle se is folder mein hain.

Official channels ki nayi videos lane ke liye (`new.csv` mein aati hain):

```bash
python3 tools/update.py
```

## Kaunsi file mein kya hai

| File | Kya hai |
|---|---|
| `videos.csv` | Interview room ki interrogations (10 min se lambi), bodycam nahi. `published` column mein upload ki tareekh hai; khali ho to maloom nahi |
| `sources.csv` | Asli sources: police, sheriff, DA aur news channels |
| `competitors.csv` | Isi niche ke competitor channels |
| `top_viral.csv` | Sab se zyada views wali videos |
| `TITLE-DNA.md` | Viral titles ke formulas |
| `THUMBNAIL-DNA.md` | Viral thumbnails kaise bante hain |
| `VIRAL-KEYWORDS.md` | Kaunse lafz title mein chalte hain |
| `COMMENTARY-DNA.md` | Narrator kitna aur kahan bole |
| `TEMPLATE-BREAKDOWN.md` | Competitors ki editing ke styles |
| `new.csv`, `seen.json`, `used.json` | Sirf aap ke PC ki files: nayi, dekhi hui aur use ki hui videos |
