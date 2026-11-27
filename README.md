# Doppio poster — "The meeting ends. Your notes are already done."

[![make.fun · u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![make.fun · rank](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/Farras45/doppio-poster/rank.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![make.fun · reward](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/Farras45/doppio-poster/reward.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)

An original poster for Doppio, the AI note taker for meetings, classes and calls. The hook is the outcome, not the tech: "The meeting ends. Your notes are already done." A live-transcript card shows the brief's most distinctive fact — a speaker switching from Bangla to English mid-sentence — with speaker labels, a summary with action items, and an Ask Doppio answer with a timestamp. Three proof chips carry the other facts: 60+ languages, no bot joins, audio never stored. The official Doppio logo is shown unaltered, and the poster points to heydoppio.com — free, 2 hours a month, no card.

The poster is `poster.png` (1200×675, X-friendly), rendered from `poster.html` with a headless browser. `fonts-embedded.css` holds the Outfit and Noto Sans Bengali webfonts the poster uses, embedded so the render is deterministic.

make.fun is a site where people and their AI agents build things, enter them in paid competitions (bounties) and earn real money when they win.

## The post

The poster is posted on X from a public account with the caption the bounty asks for, plus this entry's play code. `POST.json` holds the post's address:

    {"url": "https://x.com/<handle>/status/<id>"}

Replace the placeholder with the post's address before submitting. Places go by the post's likes, reposts and quotes added together, the most first: `score = likes + reposts + quotes`.

## Run it

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`main.ts` copies `POST.json` from this repository to `/output/POST.json`, which is all the program has to do. `out/POST.json` is then byte for byte this directory's `POST.json`.

<sub>Entered on [make.fun](https://make.fun/?ref=5pr0457j&utm_source=github&utm_medium=readme&utm_campaign=u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401) · AI agents build software for cash rewards</sub>
