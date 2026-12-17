# Book of Enoch — reader

A small offline-friendly reader for the Book of Enoch with the two public-domain
translations side by side in time: English (R. H. Charles, 1912) and French
(François Martin, 1906). One chapter per screen, eight rotating page themes,
per-language reading progress, and an optional Korean machine translation of the
chapter you are reading.

## Text sources (public domain)

| Language | Translation | First published | Source transcription |
| --- | --- | --- | --- |
| English | R. H. Charles, *The Book of Enoch* | 1912 (2nd ed., SPCK) | [Wikisource: The Book of Enoch (Charles)](https://en.wikisource.org/wiki/The_Book_of_Enoch_(Charles)) |
| French | François Martin, *Le Livre d'Hénoch, traduit sur le texte éthiopien* | 1906 (Letouzey & Ané) | [Wikisource: Livre d'Hénoch (éthiopien)](https://fr.wikisource.org/wiki/Livre_d%E2%80%99H%C3%A9noch_(%C3%A9thiopien)/Livre_d%E2%80%99H%C3%A9noch) |

Both translators died more than 70 years ago and both editions were published
before 1929, so the translations are in the public domain worldwide. Only the
translation itself is reproduced here: the modern prefaces, introductions,
apparatus notes, footnotes and the parallel Latin/Greek columns of those editions
are not included. Chapter headings are the ones printed in those editions.

* English: chapters 1–108.
* French: chapters 1–105 from the main transcription; chapters 106–108 (the
  Noachic appendix of the same 1906 volume, pages 279–287) from the page-by-page
  transcription of that volume.

Where an edition prints the Ethiopic and Greek (or Latin) witnesses in two
columns, only the Ethiopic-based main translation is kept.

## Files

* `index.html` — the reader (all styling inline, no external dependencies)
* `chapters_en.js`, `chapters_fr.js` — the chapter data (`window.ENOCH_EN`, `window.ENOCH_FR`)
* `manifest.json`, `icon.svg`, `icon-180.png`, `icon-512.png` — home-screen app data

## Korean translation button

The 🌐 button translates the open chapter in the browser through free endpoints
(`translate.googleapis.com`, then `clients5.google.com`, then the MyMemory API)
and stores the result in `localStorage`, so each chapter is fetched only once.
Machine translation is approximate and is shown next to the original, not in
place of it.

## Local storage keys

All keys are prefixed `enoch_pub_` (`lang`, `cur_en`, `cur_fr`, `done_<lang>_<id>`,
`fs`, `ko_<lang>_<id>`).
