# MP3-BritishAccent-ABT-LXX-L

Verse-by-verse Bible audio dataset in MP3 format with a British English accent for the **Accord Bible Translation of the Septuagint — Literal edition (ABT-LXX-L)**.

This repository contains the *Literal* edition of the ABT-LXX audio: a modern English translation of the Greek Septuagint that follows the Greek wording closely, verse by verse. For the complete ABT-LXX audio dataset (standard edition), see [`MP3-BritishAccent-ABT-LXX`](https://github.com/accordbible/MP3-BritishAccent-ABT-LXX).

## Dataset Overview

- **Translation:** Accord Bible Translation of the Septuagint — Literal edition (ABT-LXX-L; based on Rahlfs 1935)
- **Accent / Voice:** British English (`Edwin`)
- **Coverage:** 54 books, 1,136 chapters (28,861 verse MP3 files), including the deuterocanonical/apocryphal books of the LXX: Baruch, Bel and the Dragon, Susanna, 1 Esdras, Epistle of Jeremiah, Judith, 1–4 Maccabees, Sirach, Tobit, Wisdom of Solomon, Psalms of Solomon, and the Odes
- **Archives:** 59 `.zip` files (~2.00 GB total; each archive is under 99 MB to comply with GitHub file size limits, with longer books split by chapter range)
- **Format:** MP3 (`libmp3lame`, VBR `-qscale:a 2`)

### Directory & File Structure

Extracting all `.zip` archives into a single directory produces one folder per chapter and one MP3 file per verse:

```text
<book>_<chapter>/ABT-LXX-L_<book>_<chapter>_<verse>.mp3
```

For example, Genesis 1:1 is stored at:

```text
1_1/ABT-LXX-L_1_1_1.mp3
```

Archive filenames use the LXX book numbers used by the source text, followed by the chapter range when a book is split, e.g. `01_Genesis_1-27.zip`, `19_Psalms_76-151.zip`, `87_Sirach.zip`.

## How It Was Generated

This audio dataset was synthetically generated using AI text-to-speech rather than human narration:

- **Script:** [`build_audio.sh`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio.sh)
- **Speech Model:** [`phonon:40m-en`](https://ollama.com/library/phonon) running locally via [Ollama](https://ollama.com/) (voice: `Edwin`)
- **Encoding:** Generated WAV output converted to MP3 using `ffmpeg` (`-codec:a libmp3lame -qscale:a 2`)
- **Source Text:** Plain verse text read from `ABT-LXX-L.bible` (`VersesPlain` table), with markup tags stripped before synthesis

## License

<a href="https://github.com/accordbible/MP3-BritishAccent-ABT-LXX-L">MP3-BritishAccent-ABT-LXX-L</a> © 2026 by <a href="https://github.com/accordbible">AccordBible</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">
