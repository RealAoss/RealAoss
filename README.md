### Tools for text that is not only English

I build small, dependable open-source tools for Arabic and other non-Latin text, for keeping private data private, and for everyday jobs that deserve a proper tool. Most are pure Python with no dependencies; the browser tools run entirely on your device.

```python
>>> import ismatch
>>> ismatch.is_match("محمد عبد الرحمن الخطيب", "Dr. Mohamed Abdelrahman Al-Khatib")
True
```

**Try them in your browser, nothing to install:** [ismatch](https://realaoss.github.io/ismatch/demo/) · [wrongkeys](https://realaoss.github.io/wrongkeys/demo/) · [spelledout](https://realaoss.github.io/spelledout/demo/) · [blackbar](https://realaoss.github.io/blackbar/demo/) · [ghostglyph](https://realaoss.github.io/ghostglyph/demo/) · [pocketbench](https://realaoss.github.io/pocketbench/) · [all projects on one page](https://realaoss.github.io/)

**Desktop apps for Windows and macOS, offline:** [kitbag](https://github.com/RealAoss/kitbag) (six text tools in one window) · [leafpress](https://github.com/RealAoss/leafpress) (PDF) · [baresnap](https://github.com/RealAoss/baresnap) (photo metadata) · [twinsweep](https://github.com/RealAoss/twinsweep) (duplicate files) · [qrmint](https://github.com/RealAoss/qrmint) (QR codes)

#### Names and languages

| Project | What it does |
|---|---|
| [ismatch](https://github.com/RealAoss/ismatch) | Matches Arabic names across spellings and scripts: محمد = Mohammed = Muhammad |
| [samename](https://github.com/RealAoss/samename) | The same for Ukrainian, Russian and Belarusian names, Cyrillic and Latin |
| [tradename](https://github.com/RealAoss/tradename) | Matches company names across legal forms, abbreviations and scripts |
| [spelledout](https://github.com/RealAoss/spelledout) | Amounts in words and back, English and Arabic, 41 currencies; checks a cheque's figure against its words |
| [wrongkeys](https://github.com/RealAoss/wrongkeys) | Repairs text typed with the wrong keyboard layout: `hgsghl ugd;l` becomes السلام عليكم |
| [arabic-search-fold](https://github.com/RealAoss/arabic-search-fold) | A search key for Arabic names that ignores spelling variants |

#### Privacy and safety

| Project | What it does |
|---|---|
| [blackbar](https://github.com/RealAoss/blackbar) | Masks emails, phone numbers, cards, IBANs and secrets before you paste text into an AI chat, then restores them |
| [ghostglyph](https://github.com/RealAoss/ghostglyph) | Finds invisible and deceptive Unicode in code and prompts: hidden text, reordered code, look-alike letters |
| [cellsafe](https://github.com/RealAoss/cellsafe) | Writes CSV files that Excel opens without damage or formula injection |

#### Files and backups

| Project | What it does |
|---|---|
| [folder-change-check](https://github.com/RealAoss/folder-change-check) | Proves a backup or copy is complete with SHA-256 fingerprints |
| [restore-drill](https://github.com/RealAoss/restore-drill) | Tests whether a ZIP backup really restores |
| [folder-relay](https://github.com/RealAoss/folder-relay) | Resumes an interrupted folder copy and verifies every file |
| [duplicate-file-review](https://github.com/RealAoss/duplicate-file-review) | Finds duplicate files by content, without deleting anything for you |
| [printcheck](https://github.com/RealAoss/printcheck) | Checks a PDF before printing and produces a repaired copy |

#### Collections

- **[pocketbench](https://github.com/RealAoss/pocketbench)**: 38 small browser tools in one place, from paint and tile estimates to photo print sizes and meeting times across time zones.
- **[knacks](https://github.com/RealAoss/knacks)**: Claude Agent Skills for reviewing, writing, data and Arabic text, some with tested helper scripts.
- **[briefdesk](https://github.com/RealAoss/briefdesk)**: fill in a ready-made brief (house-guest guide, shift handover, pet-sitter note) and save or print it.
- **[onelook](https://github.com/RealAoss/onelook)**: keeps accuracy numbers honest by recording the single run against a sealed test set.
- **[quiethive](https://github.com/RealAoss/quiethive)**: a small multi-agent assistant that runs on your own computer, with what agents may read, write and fetch enforced in code.

Smaller command-line helpers for Markdown, CSV, JSON, subtitles and timesheets are in the [repository list](https://github.com/RealAoss?tab=repositories).

Issues and pull requests are welcome on any of these.
