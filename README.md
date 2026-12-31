# Ishraq (إشراق)

Prayer times, Quran, adhkar, tasbih, Qibla and a library of lessons in English, Italian and Arabic. Plain HTML, CSS and JavaScript with no build step; it installs on a phone and works offline.

Serve the folder over HTTPS (or localhost). After changing any file, raise `V` in `sw.js` so installed copies update.

| File | What it holds |
|---|---|
| `app.js` | All screens and logic |
| `words.js` | Interface text in three languages, calculation methods, city aliases |
| `data/` | Quran, translations, adhkar, cities |
| `data/library.json` | Library: `groups`, `topics` (text in `en`, `it`, `ar`; `- ` starts a bullet; `v` verses; `h` hadith numbers) and the 40 `hadith` |

Sources: Quran text from quran-json (CC BY 4.0), open tanween marks converted to standard Unicode; Clear Quran by Talal Itani and the Italian of Hamza Roberto Piccardo via Tanzil.net / quran-api; Hisn al-Muslim (Hisn-Muslim-Json); 40 Hadith in Arabic and English from fawazahmed0/hadith-api; city-timezones (MIT); Adhan (MIT); Amiri Quran font (OFL).
