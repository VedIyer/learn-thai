# Learn the Thai Alphabet

A free, interactive web app for learning the Thai script — all 44 consonants, 28 vowels, tone rules, syllable reading, and 62 starter words.

**Live site:** https://YOUR-USERNAME.github.io/learn-thai/

No accounts, no ads, no tracking, no backend. It's a single HTML file that runs entirely in your browser and works offline.

## Features

- **Guided lessons** — letters are grouped into 10 levels ordered by usefulness, introduced a few at a time
- **Spaced repetition** — every letter climbs Learning → Familiar → Strong → Mastered, with reviews that come due on a schedule and demote when you miss
- **Mixed exercises** — multiple choice both directions, match-the-pairs, tone class questions, and type-the-sound at higher stages
- **Tone rules trainer** — the full five-tone system (consonant class + live/dead syllable + tone marks), with a step-by-step explanation after every answer
- **Syllable reading** — blend consonants, vowels, and final consonants, with live/dead labelling
- **First words** — 62 real words across numbers, greetings, food, people, verbs, and adjectives
- **Reference charts** — browse all consonants and vowels with acrophonic names, meanings, and tone classes
- **Audio throughout** — uses your device's built-in Thai text-to-speech, with a slow-speech toggle
- **Dark mode**, keyboard shortcuts (1–5 to answer, Enter to continue), and full mobile support
- **Bilingual interface** — switch the whole UI between English and 日本語 with one tap, so Japanese speakers can learn Thai too

## Privacy

Your progress is stored in your browser's `localStorage` — on your own device only. Nothing is uploaded, nothing is shared, and there's no server to send it to. Use the "Reset stats" button in the Review tab to clear it anytime.

## Running it

Open `index.html` in any browser. That's it — no build step, no dependencies, no install.

To host it yourself, drop the file on any static host (GitHub Pages, Netlify, Cloudflare Pages).

## Notes and limitations

- Audio requires a Thai text-to-speech voice on your device. Most phones have one built in; some desktops need a Thai language pack installed.
- Romanization is approximate, as it always is for Thai. Tone marks in the vocabulary follow the common convention: `à` low, `â` falling, `á` high, `ǎ` rising, plain = mid.
- The tone rules trainer generates rule-correct syllables for drilling; some combinations are valid by the rules but rare in real words. Special patterns like the leading-`ห` are not covered yet.
- Spaced repetition uses a fixed interval ladder (30 min → 4 h → 1 day → 3 days) rather than a fully adaptive algorithm.

## Contributing

Issues and pull requests are welcome — especially corrections from native speakers on romanization, vocabulary, or tone rules.

## License

MIT — free to use, modify, and share.
