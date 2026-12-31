# 🖼️ Viral thumbnail kaise banayein

Humne competitors ke 48 sab se viral thumbnails dekhe (212K se 15.6M views). Un mein se 36 interview room wale hain, neeche unhi ka nichod hai.

`thumbnail.py` isi se prompt banata hai. Competitor ki image kabhi copy ya upload mat karo, sirf style dekho.

## 1. Criminal kaisa dikhe

| Cheez | Data |
|---|---|
| Room mein kursi par baitha | **100%** (36/36) |
| Kitna dikhe | **Kamar tak 61%** · poora room 33% · sirf chehra **6%** |
| Image saaf aur sharp | **92%**. Asli CCTV frame ko saaf aur bara karo, naya insaan mat banao |
| Chehre ka expression | Defensive / blank **33%** · smug / hansta **31%** · shock / confused **22%** · rota / girgirata **14%** |

Room hamesha dikhe: table, kursi, deewar, CCTV angle. Detective aksar peeche se ya side par hota hai.

## 2. Text

| Cheez | Data |
|---|---|
| Kitne lafz | Aam taur par **2-3** (1 se 8). 8 se zyada kabhi nahi |
| Size | Image ki height ka **~12%** (10-20%). **Poori screen bharne wala text nahi** |
| Rang | **Safed** (~89%) + black outline ya shadow. Kabhi 1 lafz laal ya peela |
| Jagah | Upar (47%), upar left / right (28%). Chehre ke upar nahi |
| Kya likha ho | **Asli line (quote) 56%** · label jaise KILLER, PURE EVIL 44% |

### Asli viral misaalein

"Why was I arrested if I'm not under arrest?" · Master Manipulator · You have me on camera? · But I HATE HER. ·
I WOULD NEVER DO SUCH A THING · "THE BODIES A MILE FROM YOUR HOUSE" · it's all on CAMERA? · PURE EVIL ·
My baby my choice. · it's on camera!? · SHE WAS A STUDENT? · "I'm going to prison?" · I Felt NOTHING ·
thinks she's fooling cops · "Her Skin Peeled Off" · i need to go home. · Sorry for looking so rough ·
BLAIR THINKS NO ONE SAW HIM · He was so lazy. I just couldn't take it anymore. · *slips up* · *SHOCKED*

**Qaida:** quote **transcript se asli** ho. Jhooti line kabhi nahi.

## 3. Graphics

| Graphic | Kitne thumbnails |
|---|---|
| REC / AXON camera look (laal dot, battery, corner brackets, timecode) | **~50%** |
| Laal arrow criminal ki taraf | ~19% |
| Chehre ka chhota box (mugshot jaisa) | ~8% |
| Kuch nahi | ~19% |

Ek hi bari cheez rakho: arrow **ya** REC look. Dono mat thuso.

## 4. Starred slang: HAR thumbnail par (HARD)

**Har thumbnail par ek slang line lazmi hai, hamesha star (*) ke saath** (YouTube ad-safe).

1. Pehle transcript ki asli gaali lo. `thumbnail.py` khud dhoond kar `slang_lines.txt` mein rakhta hai.
2. Transcript mein na ho to case ke hisaab se 2-5 lafz ki line banao: `thumbnail.py <p> --text "..."`

| Case mein kya ho raha hai | Misaal |
|---|---|
| Jhoot pakda gaya | "SHE'S F*CKING LYING" |
| Detective ka gussa | "CUT THE B*LLSH*T" |
| Suspect ka inkaar | "I DIDN'T DO SH*T" |
| Ghabrahat | "OH SH*T…" |
| Bachcha / qatl | "YOU SICK B*STARD" |

Criminal **kursi par baitha chilla raha** ho: moonh khula, aage jhuka, gussa. Kamar tak dikhe, aur room bhi.

### Kaunsa lafz kaise likhna hai

| Asli lafz | Thumbnail par |
|---|---|
| fuck / fucking / fucked | F*CK · F*CKING · F*CKED |
| motherfucker | MOTHERF*CKER |
| shit / bullshit / bullshitting | SH*T · BULLSH*T · BULLSH*TTING |
| bitch / son of a bitch | B*TCH · SON OF A B*TCH |
| bastard | B*STARD |
| asshole / ass | A**HOLE · A** |
| damn / goddamn | D*MN · GODD*MN |
| hell | H*LL |
| piss / pissed | P*SS · P*SSED |
| dick / dickhead | D*CK · D*CKHEAD |
| cocksucker | C*CKSUCKER |
| crap | CR*P |
| screw you | SCR*W YOU |
| whore / slut | WH*RE · SL*T |
| jackass / dumbass | JACK*SS · DUMB*SS |
| prick | PR*CK |
| douchebag | D*UCHEBAG |
| scumbag | SC*MBAG |
| shut the fuck up | SHUT THE F*CK UP |
| what the fuck | WHAT THE F*CK |
| go to hell | GO TO H*LL |
| piece of shit | PIECE OF SH*T |
| fuck you / fuck off | F*CK YOU · F*CK OFF |

Bina gaali ke strong lafz: LIAR · PSYCHO · MONSTER · KILLER · PURE EVIL · "I DIDN'T DO IT" · "AM I UNDER ARREST?"

**Kabhi nahi:** nasli, mazhabi ya jinsi-rujhan wali gaaliyan (strike aur demonetize ka khatra), bina star ke gaali, jhooti quote.

## 5. Frame aur skin (HARD)

- Default **REC camera frame** hai: chhota laal REC dot, battery, patle safed corner brackets, timecode, "CAM 01". Bilkul asli CCTV jaisa.
- **Side par rangeen border ya laal glow nahi.** Sirf laal arrow chahiye to `--style clean`.
- Image saaf aur sharp ho, lekin **skin natural** lage: pores, jhurriyan, halki CCTV grain. Plastic ya glossy AI skin nahi.

## 6. Ye mat karo

- Bodycam, outdoor ya gari wala layout
- Poori screen bharne wala bara text (12% height kaafi hai)
- Sirf chehre ka close-up jis mein room na dikhe
- Naya ya nakli chehra. Hamesha asli frame ka insaan
- Naam, shehar, khoon, hathiyar
