# Ishraq: guide for Claude

Muslim daily companion app, live at https://my-ishraq.github.io/. The owner is a design student, not a programmer: explain in plain words and give the link when done.

- Pushing to `main` publishes the site (GitHub Pages, about a minute). No build step, no pull request needed. `README.md` lists the files.
- **Raise `V` in `sw.js` with every change**, or installed copies keep the old version. List new files there too.
- Every phrase exists in English, Italian and Arabic, in that order (`words.js`, `data/library.json`). Arabic is right to left.
- Never change the localStorage key `muslim-app` or the shape of saved data without converting it: people's prayer ticks and saved verses live there.
- Never retype Quran or hadith text; take it from the sources in `README.md`. Lessons follow mainstream Sunni teaching, say where the schools differ, and point to a scholar for rulings.
- To add a lesson, add an entry to `topics` in `data/library.json`; the screens build themselves.
- Before pushing, serve the folder locally and check in a phone-sized browser, in all three languages: no errors, no sideways scrolling, and an offline reload works. After pushing, check the live site.
- The old address, `muslim-app/` in the repository `xmoe02/xmoe02.github.io`, only redirects here. Leave it as it is.
