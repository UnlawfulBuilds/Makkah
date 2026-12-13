# Quran Reader — GitHub Pages

A static Quran reader with one surah per view, search, a symbols and counts guide, and optional streamed recitation. This archive contains the ready-to-deploy website. **No build step or account credentials are required.**

## Publish with GitHub Pages

1. Create a repository on GitHub (a public repository works with GitHub Pages on GitHub Free).
2. Unzip this archive on your device. Upload the **contents** to the repository, preserving the folder structure. `index.html` must be at the repository root, alongside `assets`, `data`, and `licenses`—not inside another wrapping folder. You can use GitHub’s **Add file → Upload files** page or GitHub Desktop, then commit the files.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose the branch containing the files (normally `main`) and **/(root)**, and save.
4. Wait for GitHub Pages to deploy. The site URL is normally `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`. GitHub will display the actual URL on the Pages settings screen. A repository named `YOUR-USERNAME.github.io` uses the root address instead.

The included `.nojekyll` file tells GitHub Pages to publish this static site without Jekyll processing. If your device hides dotfiles when uploading, include it if possible; the app does not depend on Jekyll-specific features.

## Files

- `index.html` — entry point and guide.
- `assets/` — styles, reader and player scripts, bundled Arabic font, and ZIP decompressor.
- `data/` — bundled Quran text, experimental count annotations, filtered word timing metadata, and the word-audio byte index. **Do not alter the Tanzil Quran text.**
- `licenses/` and `assets/fonts/Amiri-OFL.txt` — third-party notices and licenses.
- `AUDIO-COVERAGE.md` — limitations and approximate structural coverage of word timings.
- `.nojekyll` — GitHub Pages configuration.

All 114 surahs are in this static site. Navigation uses fragments such as `#surah-19` or `#ayah-2-255`, so links work under a repository subpath without server-side routing. Tap an ayah and press Play; while reciting, tap another ayah to jump to it and continue. Use the surah selector, search, or Previous/Next to move between surahs.

## Important limitations

- Audio recordings stream from third parties and require internet access. They are not bundled. Availability, CORS and provider policies can change. **Before publishing, independently check that your use of each underlying recording is permitted.**
- A selected-reciter word clip uses approximate automatically generated timings. If unavailable, the default option can use a clearly identified *different, unidentified* QuranHive voice; this can be disabled under **Audio settings & sources**. Some word clips are unavailable. The clips and timings have not been fully verified.
- Colored pronunciation/count marks are experimental and may be wrong or missing; they are not a certified tajweed edition. Consult a qualified teacher. The stars mark the 22 `ۘ` signs in this particular Tanzil edition, not all possible stopping conventions.
- The text, font and guide are included in these files and can be served locally without an internet connection; audio cannot. Accessing the GitHub Pages site initially requires internet. This package does not install a service worker and does not guarantee an offline browser cache.

To test locally without a build system, run `python3 -m http.server 8000` from this directory and open `http://localhost:8000/`. The separate full-source archive supplied with this project contains the data builders and tests.

## Credits and licenses

- Quran text: Tanzil Project, Uthmani 1.1, https://tanzil.net/ and https://tanzil.net/updates/. The verbatim text and notice are in `data/quran.js`; see `licenses/Tanzil-notice.txt`. Tanzil permits redistribution of verbatim text with its notice, attribution and link, but prohibits changing the text.
- Verse recordings: EveryAyah and the named reciters, https://everyayah.com/. The recordings have separate rights; no blanket recording license is granted here.
- Word timing data: Collin Fair, quran-align, https://github.com/cpfair/quran-align, CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. **Modified** by mapping, filtering, reordering and compacting. See `licenses/quran-align-README.txt` and `licenses/quran-align-CC-BY-4.0.txt`.
- Optional separate word clips: QuranHive, https://huggingface.co/datasets/quranhive/quran_word_by_word_audio, dataset marked CC BY 4.0; underlying performer and recording rights are unverified. Only an index is bundled, not the recordings.
- Annotation derivation: ghunna 0.1.1 (MIT), with additional experimental transformations; see `licenses/ghunna-MIT.txt`.
- Typeface: Amiri Quran, SIL Open Font License; see `assets/fonts/Amiri-OFL.txt`.
- ZIP decompression: fflate 0.8.2 (MIT); see `licenses/fflate-MIT.txt`.
