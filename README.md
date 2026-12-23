# Khmer interpreter practice

A free phone web app for Khmer speakers who want paid work as interpreters.

**Open it: https://ozfer.github.io/khmer-interpreter-practice/**

- 768 words with English sound and a speech check: 271 medical, 245 court, 252 immigration,
  grouped into 26 topics
- A Khmer–English dictionary with about 12,000 Khmer words, from Wiktionary
- 11 practice calls: 5 medical, 3 court, 3 immigration
- Rules of the job, a 28-question practice test that follows your field, and steps to
  certification and paid work in all three

## Help wanted

This is a small free project and there is plenty to do. If any of it is yours, open an
issue or a pull request at
<https://github.com/Ozfer/khmer-interpreter-practice/issues>.

- **Khmer speakers.** 530 of the 768 words are drafts that no fluent speaker has checked.
  Most of the court and immigration Khmer is in that pile: printed Khmer legal vocabulary
  is scarce, so those words lean on a general dictionary and on my own best attempt.
  Open the app, turn on "Only drafts that need a Khmer speaker's check" in the word list,
  and tell me what is wrong. You can also fix a word inside the app and copy out your
  corrections.
- **Court and immigration interpreters.** There is now a topic on the interpreter's own
  role in court, and one on rights and red flags in immigration. Both are written from
  reading, not from years in the booth. If I have the practice wrong, tell me.
- **Working interpreters.** The job pages cover certification, pay and the rules of the
  job. If something there is out of date or wrong for your state, say so.
- **Court and immigration job advice.** The steps now cover court certification and
  immigration court work, checked against the state court websites in December 2026.
  Fees, exam dates and which languages a state certifies all change every year. If your
  state is wrong, or if you have actually sat one of these exams in Khmer, say so.
- **Careers advice.** How you actually got hired, what the tests were really like, which
  agencies are worth it, what you wish you had known. That is the part no handbook covers
  and it would help the people using this.
- **More practice calls.** There are eleven. If you have interpreted a kind of call that
  is not here — a 911 call, a school meeting, a workers’ compensation hearing, a hospital
  discharge — write out how it went and it can become one.
- **Anything else.** Bugs, wording, accessibility, translations of the app itself.

You do not need to know how to code to help. An issue in plain English is enough.

The speech check needs Safari on an iPhone, Chrome on Android, or Chrome or Safari on a computer. It does not work in Brave on a computer, or inside apps like Messenger and Facebook. Chrome on a computer can also check Khmer speech. Safari and iPhones check English only. Progress and recordings stay on your own device.

This is for practice only, not for use during a real medical visit. Some of the Khmer is a draft and is marked that way in the app. If you see a mistake, please open an issue.

The app is one page, `index.html`, and its dictionary, `dictionary.json`. There is no build step. It was written with Claude, an AI.

## Dictionary credit and license

`dictionary.json` comes from [Wiktionary](https://en.wiktionary.org/wiki/Category:Khmer_lemmas), a free dictionary written by volunteers. The Khmer entries (Wiktionary of October 1, 2026) were read with [Wiktextract](https://kaikki.org/dictionary/Khmer/). The Khmer translations on English pages were read on December 23, 2026. The two were then joined, shortened and put into a new format.

76 of the app's own 768 words also take their Khmer from Wiktionary, and are marked as
such in the app, on the "Where the words came from" page.

That file, and only that file, is under the [Creative Commons Attribution-ShareAlike 4.0 license](https://creativecommons.org/licenses/by-sa/4.0/). You can copy and change it if you credit Wiktionary, say what you changed, and share your version under the same license.
