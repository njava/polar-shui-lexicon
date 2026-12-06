# Polar-shui Lexicon · 泐睢词藏

[简体中文](README.zh-CN.md) · [Data manifest](manifest.json) · [Licensing](LICENSE.md) · [Acknowledgments](ACKNOWLEDGMENTS.md)

Polar-shui Lexicon is an offline dictionary for reading Shuishu (水书), the traditional writing of the Sui people (水族) of Guizhou, China, and for looking up spoken Sui. You can look up a written word by its Chinese meaning, follow its signs into a sentence, or compare how a word is pronounced in Sandong, Yangan and Pandong. Glosses are in Chinese, with English equivalents for some spoken vocabulary. The Chinese project name is 泐睢词藏 (Mandarin *lè suī cí cáng*).

## Reading a dictionary entry

The term **甲子** (*jiǎzǐ*, the first stem–branch pair in the traditional calendar) has the Sui reading **ȶa:p⁷ ɕi³**. Its term record lists the two signs in order. A sentence containing the pair has the following Chinese glosses, one for each sign.

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Gloss | 第 | 四 | 甲 | 子 | 戊 | 申 | 日 | 凶 |
| Reading in this sentence | ti⁶ | ɕi⁵ | ȶa:p⁷ | ɕi³ | mu⁶ | sən¹ | van¹ | ɕoŋ¹ |

The full Chinese translation reads “在第四元，甲子和戊申这两个日子都属凶。” In the fourth cycle, both the *jiǎzǐ* and *wùshēn* days are inauspicious. To follow a sign across entries, match a term’s `form_ids` or a sentence token’s `form_id` to `id` in the character table.

## Data in edition 1.0.0

Each file in `data/` uses UTF-8 JSON Lines, with one record per line.

| Look up | Records | Contents |
| --- | ---: | --- |
| [Written signs](data/characters.jsonl) | 1,835 | Readings and Chinese meanings for individual forms |
| [Dictionary headwords](data/headwords.jsonl) | 471 | Head forms, variants and pronunciations linked to 584 senses |
| [Words and phrases](data/terms.jsonl) | 818 | A word’s meaning, reading where recorded, and signs in order |
| [Written sentences](data/sentences.jsonl) | 4,680 | Contextual readings and glosses for individual signs. Four entries also have a project-written Chinese sentence translation in `translation_zh` |
| [Chinese–Sui index](data/chinese-sui.jsonl) | 11,675 | Search a Chinese headword or its Mandarin pinyin and consult the available Sui transcriptions and senses |
| [Spoken Sui by locality](data/dialects.jsonl) | 10,057 | 9,991 vocabulary records, 21 phrases and 45 sentences with Chinese translations |
| [Sui Latin spellings](data/spellings.jsonl) · [Wiktionary adaptations](data/spellings-wiki.jsonl) | 104 + 303 | Modern spellings, Chinese glosses and review status |

## Compare a word across villages

Run this Python 3 example from the repository root or the unpacked dictionary directory. It looks up 雨 (“rain”) at three survey sites.

```python
import json

with open("data/dialects.jsonl", encoding="utf-8") as records:
    for line in records:
        entry = json.loads(line)
        if entry["gloss_zh"] == "雨" and entry["site_code"] in {"SD", "PD", "BL"}:
            print(entry["site"], entry["text"])
```

| Survey site | Recorded pronunciation |
| --- | --- |
| Shuigen village, central Sandong (SD) | fən¹ |
| Pandong village, Pandong (PD) | hwən¹ |
| Banliang village, Yangan (BL) | pjən¹ |

All three sites record tone category 1 for this word, with different initial consonants. Each row carries its own `site`, `variety` and transcription convention (`notation`).

## Working with reviewed data

In the Chinese–Sui index, 82 entries are marked `verified`, 2,701 are `draft`, and 8,892 are `needs_review`. Use `review_status` to select entries and `reviewed` and `pending` to inspect particular fields. In written sentences, each token has its own `pending` list. A missing reading or gloss is `null`, and □ marks an unresolved sign. For input-method use, `input_ready` selects 566 terms and 2,962 written sentences.

Shuishu text uses the font dependency listed in the release manifest. [Polar-shui font project](https://github.com/njava/polar-shui) · [Manifest](manifest.json)

When reusing the dictionary, credit the edition and retain the terms for the tables you use. We thank the Sui speakers, manuscript custodians, authors and editors who made this collection possible. [License scope](LICENSE.md) · [Collective credits](ACKNOWLEDGMENTS.md) · [File checksums](SHA256SUMS)
