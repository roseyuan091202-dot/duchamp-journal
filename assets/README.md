# Duchamp Journal 笃象 — English archive

The English editions of everything we have published so far, while our website is under construction.

- `index.html` — homepage: latest article, earlier pieces, how we publish, working with us, who we are
- `optogenetics.html` — The truth about optogenetics: how close is a Nobel-winning technology to restoring sight?
- `vermeij.html` — World Sight Day · Exploring the shape of life: Geerat Vermeij
- `helen-keller.html` — World Sight Day · The woman who taught the world to see
- `seeing-without-the-eye.html` — Issue 1 · Seeing without the eye
- `no-001.html` — No. 001 · When a computer looks into your eye
- `about.html` — About us

Homepage images live in `assets/archive/`. Every article file is self-contained (images, fonts and scripts inlined) and opens offline.

Audio editions live in `assets/audio/` (English, AI voice "Simone" from ElevenLabs, model Eleven v4 Turbo). The homepage shows a player for any story whose `<div class="audio" data-src="…">` file exists. To add one, drop the MP3 into `assets/audio/` and add that line under the story. Stories without a file keep the short read-aloud button, which uses the browser's own voice. The narration scripts used to generate each file are in `assets/audio/scripts/`.

Chinese editions (added 2026-12-11): `tracy-zh.html`, `optogenetics-zh.html`, `helen-keller-zh.html`. Each article page has a link to its other-language edition at the top. On the homepage, switching to 中文 points every story that has a Chinese edition (`data-zh` on its `<article>`) to that page; stories without one are marked 仅英文版. Images for the Tracy conversation live in `assets/tracy/`.
