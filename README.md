# Everyday Texts (General Training)

Notices, adverts, timetables and leaflets with General Training Section 1 style questions.

Part of the [IELTS Study Suite](https://github.com/Apurba94/ielts-study-suite): 100 free study apps for IELTS. This one is for the IELTS General Training test. It works offline, as a Windows program or in the browser.

## Download and run

- **Windows:** download `Everyday Texts (General Training).exe` from the [latest release](https://github.com/Apurba94/ielts-gt-everyday-texts/releases/latest) and open it. Nothing to install. It opens in its own window and saves your progress in your user folder.
- **Browser:** open it online in the suite's web edition at https://ielts-study-suite.vercel.app/apps/ielts-gt-everyday-texts/ . Progress stays in that browser.
- **From source:** `python launcher.py` (Python 3.10 or later, no packages needed).

## What it does

Section 1 of General Training Reading uses short everyday texts: notices, advertisements, timetables and leaflets. Questions ask about details such as prices, times and rules. Six original texts with True, False or Not Given, matching and short-answer questions.

Sections: Texts, Progress, About.

## How to use it

1. Skim the text to see what kind it is and how it is organised.
2. Scan for the detail each question needs: a time, a price, a rule.
3. For True, False or Not Given, be strict: if the text does not say it, it is Not Given.

## Good to know

- All questions, passages, recordings and definitions were written for this suite. None are official IELTS questions. For official practice, use the materials on ielts.org and from the test partners.
- It follows IELTS as delivered on computer in 2026. Formats change, so check ielts.org before your test.
- Listening uses the voices installed on your computer, which sound less natural than real test recordings.
- Feedback on writing and speaking counts what a program can count honestly, such as length and linking words. It is not an IELTS band score. Band conversions for Listening and Reading are approximate.
- Not endorsed by or affiliated with the British Council, IDP or Cambridge University Press & Assessment. IELTS is a registered trademark of its owners.

## For developers

The app is plain HTML and JavaScript in `web/`, run by a small Python launcher that serves it on 127.0.0.1 only and needs a secret token for saving. Tests: `node --test "tests/*.test.js"` (29 tests) and `python -m unittest discover -s tests`. Build the .exe with `python build_exe.py`.

Built with AI assistance (Claude Code). MIT licence. By JANIN A APURBA.
