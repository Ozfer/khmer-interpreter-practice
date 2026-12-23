# Khmer interpreter practice

A free phone web app for Khmer speakers who want paid work as interpreters.

**Open it: https://ozfer.github.io/khmer-interpreter-practice/**

- 179 medical, court and immigration words, with English sound and a speech check
- A Khmer–English dictionary with about 12,000 Khmer words, from Wiktionary
- 5 practice medical calls
- Rules of the job, a practice test, and steps to certification and paid work

The speech check needs Safari on an iPhone, Chrome on Android, or Chrome or Safari on a computer. It does not work in Brave on a computer, or inside apps like Messenger and Facebook. Chrome on a computer can also check Khmer speech. Safari and iPhones check English only. Progress and recordings stay on your own device.

This is for practice only, not for use during a real medical visit. Some of the Khmer is a draft and is marked that way in the app. If you see a mistake, please open an issue.

The app is one page, `index.html`, and its dictionary, `dictionary.json`. There is no build step. It was written with Claude, an AI.

## Dictionary credit and license

`dictionary.json` comes from [Wiktionary](https://en.wiktionary.org/wiki/Category:Khmer_lemmas), a free dictionary written by volunteers. The Khmer entries (Wiktionary of October 1, 2026) were read with [Wiktextract](https://kaikki.org/dictionary/Khmer/). The Khmer translations on English pages were read on December 23, 2026. The two were then joined, shortened and put into a new format.

That file, and only that file, is under the [Creative Commons Attribution-ShareAlike 4.0 license](https://creativecommons.org/licenses/by-sa/4.0/). You can copy and change it if you credit Wiktionary, say what you changed, and share your version under the same license.
