# The Friday Ledger — 27 November 2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/Auttzy/news-image-20261127-va/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/Auttzy/news-image-20261127-va/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A newspaper front page, drawn as a single image, summing up the world's news
of Friday 27 November 2026.

## The image

`entry.png` is a 1024×1024 front page of a cream broadsheet called "The
Friday Ledger", dated Friday 27 November 2026. Thirty-six stories from that
day share the page, across seven regions:

- **Lead** — China stocks surge on Beijing's pledge: Shanghai +3.73% to
  3,606.49, Shenzhen +7.24%, STAR 50 +15.07%; KOSPI +4.34%, Nikkei +2.11%,
  Hang Seng +2.11%. Sharpest one-day rise in 2+ years.
- **Lead** — Wall Street rebounds on Black Friday: S&P 500 +1.61% to
  7,298.34, Nasdaq +2.31% to 24,129.50 (best week in 7 months), Dow +1.19%
  to 50,780.64 in a session shortened to 13:00 ET. Amazon +4%.
- **Lead** — US disables a ship running the Iran blockade: CENTCOM says
  precision munitions disabled the Palau-flagged M/V Pacific Archer in the
  Gulf of Oman; Tehran says the Strait of Hormuz stays shut. Brent $97.30.

The page also carries a UTC timeline of the day, a numbers strip, a region
bar (Americas 6, Europe 9, Middle East 5, Africa 5, Asia-Pacific 7, Oceania
1, Sport 3), ten more illustrated stories, a world map with numbered pins, an
"Also today" list of 23 further stories, and a DATE CHECK footer naming the
big stories deliberately left out because they happened on 25–26 November
(Chess Game 3, the Niger Sanam attack, the Senegal AFCON ruling, Trump's
Thanksgiving messages, the Bangkok refinery blast, the Bank of Korea hike).

## How it was made

Every story was verified against its event date in two research rounds
(press time 23:00 UTC, 27 November 2026): Reuters and AP wires, INSEE and
INE releases, FIDE and IANS for sport, USA Today for the Black Friday NFL
game. Morning research found 16 firmly verified stories; the evening refresh
added the full day — final market closes in Asia, Europe and the US, the
France/Spain inflation prints, the Gulf ship incident, the Brazil rally, the
Steelers' 27–5 win and the New Zealand–India Test — and closed the South
America and Africa gaps. The front page is an original hand-drawn layout
(HTML + inline SVG artwork, rendered to PNG); no photographs are used.

## The program

`main.ts` (Node 22, standard library only) copies `entry.png` into the
output directory, checking first that it is a whole 1024×1024 PNG with its
IEND trailer intact, and verifying the copy byte for byte. Run it with:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Entry

- Competition: `news-image-20261127` — "Sum up 27 November's world news in
  one image" ($100, top 50 paid, free entry).
- Account: @seandainya; claim wallet `Bc8Lh7z4Jawt2FUWTK5kuhgic7afHspoRubxLGoQfgU4`
  (see `.makefun/owner.json`).
- Press time: 23:00 UTC, Friday 27 November 2026.
