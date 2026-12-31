# 🎤 Narrator kitna bole aur kahan

Humne 14 competitor videos naapi (2026-12-08) ke narrator kitna bolta hai.

## Seedha jawab

- Narrator video ka **~8%** ho. 45 min ki video mein ye ~3.5-4 min banta hai.
- **Shuru mein 45 second:** kaun hai, room mein kyun hai.
- **Har chapter card par 25 second:** aage kya hone wala hai.
- **Aakhir mein 30 second:** phir kya hua.

Tool ye khud set karta hai (`edit.json` ka `vo_plan`).

## Data se kya pata chala

- Sab se zyada views wale 6 channels mein narrator **7-24%** hai. Pehle 2 min mein woh 45-100 second bolta hai.
- Us ke baad har ~5-7 min par **15-55 second** bolta hai, jab scene badle ya naya evidence aane wala ho. Aakhir mein ek outro hota hai.
- Jahan narrator ~0-2% hai (TruRed, Crime Circus, Only Interrogations), wahan views kam hain.
- Stranger Crimes (67%) sab se alag hai, woh documentary jaisa hai.

## Poora data

| Channel | Views | Video | Narrator | % | Pehle 2 min | Blocks | Kahan (min:sec, lambai) |
|---|---|---|---|---|---|---|---|
| Red File | 16.0M | 41 min | 9.9 min | 24% | 100s | 13 | 0:08 (18s), 0:34 (17s), 0:55 (138s), 8:32 (36s), 9:16 (13s), 12:50 (47s), 18:46 (5s), 21:51 (23s), 34:13 (42s), 35:33 (10s) |
| Red Tree Crime | 15.6M | 33 min | 3.5 min | 10% | 45s | 9 | 0:00 (19s), 1:31 (43s), 6:09 (31s), 21:52 (28s), 23:43 (5s), 26:09 (17s), 28:45 (19s), 30:41 (20s), 32:52 (28s) |
| Red Tree Stories | 7.6M | 56 min | 2.4 min | 4% | 52s | 7 | 0:00 (16s), 1:22 (36s), 3:13 (14s), 7:02 (23s), 15:14 (25s), 26:40 (14s), 36:16 (15s) |
| Interrogators Playbook | 5.0M | 56 min | 3.9 min | 7% | 49s | 5 | 0:02 (49s), 6:33 (54s), 33:15 (21s), 35:53 (56s), 54:53 (55s) |
| Interrogation Core | 4.2M | 50 min | 6.1 min | 12% | 0s | 8 | 19:18 (33s), 21:53 (179s), 29:14 (17s), 32:00 (32s), 32:49 (27s), 38:25 (25s), 41:53 (19s), 49:18 (33s) |
| Crime Cracked | 2.7M | 43 min | 4.8 min | 11% | 53s | 7 | 0:00 (53s), 4:59 (41s), 9:50 (4s), 20:27 (19s), 22:57 (56s), 35:59 (49s), 41:53 (68s) |
| TruRed CRIME VAULT | 1.6M | 39 min | 0.6 min | 2% | 0s | 2 | 16:43 (22s), 39:08 (14s) |
| Solved Files - Interrogations | 1.3M | 37 min | 2.2 min | 6% | 0s | 8 | 5:43 (28s), 11:16 (20s), 15:33 (13s), 19:32 (15s), 24:12 (8s), 29:58 (9s), 34:12 (14s), 36:10 (25s) |
| Crime Circus Cult | 1.1M | 24 min | 0.5 min | 2% | 0s | 2 | 15:07 (24s), 23:34 (9s) |
| Dark Loom Interrogations | 0.8M | 45 min | 6.0 min | 14% | 83s | 7 | 0:04 (16s), 0:26 (67s), 8:24 (26s), 16:36 (45s), 22:59 (123s), 28:52 (34s), 43:43 (52s) |
| Deadliest Hours | 0.8M | 43 min | 4.1 min | 10% | 0s | 1 | 38:48 (248s) |
| Stranger Crimes | 0.7M | 38 min | 25.9 min | 67% | 40s | 2 | 0:00 (762s), 25:19 (790s) |
| ON: Solved Crimes  | 0.7M | 44 min | 1.5 min | 3% | 0s | 2 | 29:47 (36s), 43:12 (52s) |
| Only Interrogations | 0.6M | 42 min | 1.1 min | 3% | 0s | 1 | 40:35 (65s) |

**Kaise naapa:** har video ki awaaz se Whisper ne transcript banaya, phir DeepSeek ne har line par nishan lagaya ke channel ka narrator bol raha hai ya asli tape hai.
