# Spelling Practice

A spelling bee practice app for the PSIA Grades 2–3 2026–2027 word list. It reads each word aloud, your child types it, and it scores each 20-word test. No account or sign-up needed.

Live site: https://worksheet-forge.github.io/spelling/
Setup help for families: https://worksheet-forge.github.io/spelling/help.html

## How it works

- Each test is 20 random words from the 600-word list. Words don't repeat until all 600 have come up.
- Tap the honeycomb button to hear the word again, or use **Say it slowly** and **Use in a sentence** for help.
- The score page shows every word, what was typed and the correct spelling. **Redo the missed words** retests just the misses.
- Works on iPad, iPhone, Android and computers. It can be added to the Home Screen and saved for offline use from Settings.
- Nothing is collected. Scores and progress stay in each device's browser.

## What's in this folder

- `index.html` is the app.
- `help.html` is the setup page for families.
- `audio/` holds the recorded clips (words, slow versions, sentences, letters and score messages), made with Kokoro text-to-speech. If a clip is missing, the app uses the device's built-in voice for it.
- `sw.js`, `manifest.webmanifest` and the icons let it work offline and install to the Home Screen.

The `audio` folder name must stay lowercase. GitHub Pages treats `Audio` and `audio` as different folders.
