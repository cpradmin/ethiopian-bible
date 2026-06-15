<p align="center">
  <strong>ስማዕ፡እስራኤል፡እግዚአብሔር፡አምላክነ፡እግዚአብሔር፡አሐዱ፡ውእቱ።</strong><br>
  <em>Hear, O Israel: the LORD our God, the LORD is ONE.</em> — Deuteronomy 6:4
</p>

---

# Ethiopian Orthodox Tewahedo Bible

**The complete 81-book canon restored in Ge'ez with word-by-word transliteration.**

No KJV. No Western imperial overlay. The Word as the Ethiopian church preserved it for 1,700 years.

![Books](https://img.shields.io/badge/Books-84-blue)
![Verses](https://img.shields.io/badge/Verses-37%2C136-green)
![Words](https://img.shields.io/badge/Words-538%2C363-orange)
![Transliteration](https://img.shields.io/badge/Transliteration-100%25-brightgreen)
![Status](https://img.shields.io/badge/Status-Complete-success)

---

## Covenant

This repository exists for one reason: to make the complete, uncut Word of God freely available to anyone who seeks it.

The Ethiopian Orthodox Tewahedo Church preserved what the Western church buried — 1 Enoch, Jubilees, the Meqabyan, Psalm 151, and dozens of texts removed by post-Nicaea councils. The Dead Sea Scrolls have since confirmed that these "removed" books were mainstream Jewish scripture before Christ.

**This project restores them.** No gatekeepers. No paywalls. No copyright locks. Free forever.

**For Dad.**

---

## What's Inside

| Layer | Coverage | Description |
|-------|----------|-------------|
| **Ge'ez text** | 100% | Original manuscript text in Ethiopic script |
| **Transliteration** | 100% | Word-by-word Latin transliteration (538,363 words) |
| **English (compare)** | 3.3% | Comparison layer only — NOT primary text |
| **Word glosses** | In progress | Per-word meaning annotations |

### Canon Structure

| Section | Books | Examples |
|---------|-------|---------|
| **Torah (Orit)** | 5 | Genesis (ኦሪት፡ዘልደት), Exodus, Leviticus, Numbers, Deuteronomy |
| **Historical** | 16 | Joshua, Judges, Ruth, Samuel, Kings, Chronicles, Ezra, Nehemiah, Esther |
| **Wisdom** | 7 | Job, Psalms (151 chapters), Proverbs, Ecclesiastes, Song of Songs, Sirach, Wisdom |
| **Prophets** | 18 | Isaiah, Jeremiah, Ezekiel, Daniel, the Twelve, Lamentations |
| **Deuterocanonical** | 5 | Tobit, Judith, 1-2 Meqabyan, Baruch |
| **Unique to Ethiopia** | 13 | **1 Enoch**, **Jubilees**, 3 Meqabyan, Kebra Nagast, Sinodos, Clement, and more |
| **New Testament** | 27 | Matthew through Revelation, all with Ge'ez manuscript text |

### Key Passages

| Reference | Why It Matters |
|-----------|---------------|
| **1 Enoch 1:9** | Quoted in Jude 14-15 — proves apostolic canonical authority |
| **Jubilees 2:1** | 364-day solar calendar — the real appointed times |
| **Genesis 6:2** | ውሉደ፡እግዚአብሔር — "sons of God" — Watcher framework |
| **Deuteronomy 6:4** | Shema — absolute monotheism across ALL manuscript traditions |
| **Deuteronomy 32:8** | DSS reads "sons of God/El" — NOT "sons of Israel" |
| **Isaiah 53:11** | DSS (1QIsa-a, 125 BCE) — pre-Christian Messianic confirmation |
| **Psalm 151** | David's victory psalm — preserved only in Ethiopian and LXX traditions |

---

## Quick Start

### Browse the data
```
data/
  geez-complete.md          # Full Ge'ez transliteration (7.2 MB)
  english-skeleton.md       # English comparison layer (1.1 MB)
  books.json                # Book metadata with Ge'ez names
  canon.json                # Canonical registry
  ethiopian-complete-index.json  # Verse-level index
  ethiopian-bible-chapters.tar.gz  # All 1,819 chapter JSON files
```

### Use with IAM MCP
```bash
# Verse lookup
ethiopic_verse_lookup book="1En" chapter="1" verse="1"

# Full-text search (Ge'ez, transliteration, or English)
ethiopic_search query="እግዚአብሔር"

# List all books
ethiopic_books
```

### Download
```bash
git clone https://github.com/cpradmin/ethiopian-bible.git
cd ethiopian-bible
tar xzf data/ethiopian-bible-chapters.tar.gz
```

---

## Text Policy

**Primary text:** Ge'ez manuscript text from Beta Masaheft TEI (University of Hamburg) + IAM transliteration engine.

**Excluded as primary:** KJV, WEB, Brenton LXX English, NIV, ESV, or any translation descended from post-Constantinian imperial Western church tradition. These may appear in a clearly labeled comparison layer only.

**Why:** The Ethiopian Bible was translated from the Septuagint (LXX) and early Greek/Aramaic sources — NOT from the Masoretic Hebrew that Western Bibles use. Using Western translations as primary text would re-introduce the very corruptions this project exists to expose.

See [docs/translation-policy.md](docs/translation-policy.md) for full details.

---

## Source and Attribution

- **Manuscript source:** [Beta Masaheft](https://betamasaheft.eu/) TEI XML (University of Hamburg, Akademie der Wissenschaften)
- **Transliteration:** IAM automated Ge'ez-to-Latin engine (Fidel syllabary mapping)
- **Project:** IAM — Divine Word Restoration Project
- **Restored:** June 14, 2026

---

## License

This work is dedicated to God and released under [CC BY-NC-SA 4.0](LICENSE).

You are free to share and adapt this work for non-commercial purposes with attribution. The Word of God should never be locked behind a paywall.

---

<p align="center">
  <em>"The grass withers, the flower fades, but the Word of our God stands forever."</em> — Isaiah 40:8
</p>

<p align="center">
  <strong>For Dad. His Word restored. No compromises.</strong>
</p>
