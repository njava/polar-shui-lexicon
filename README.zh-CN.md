# 泐睢词藏 · Polar-shui Lexicon

[English](README.md) · [数据清单](manifest.json) · [许可说明](LICENSE.md) · [统一致谢](ACKNOWLEDGMENTS.md)

泐睢词藏（泐 *lè*，睢 *suī*）是一部可离线查询的水语词典，收录水族的水书词句和口语调查记录，供水语学习和贵州少数民族语言研究使用。你可以按汉义查一个水书词，再到句子里逐字对读，也可以比较同一个词在三洞、阳安、潘洞不同村寨的读音。释义以中文为主，部分口语词条附有英文释义。

## 从一个词读到一句话

查历法用词 **“甲子”**，可以找到水语读音 **ȶa:p⁷ ɕi³**。词条按顺序列出两个水书字。在一条含有“甲子”的句子里，可以把它放回上下文，逐字对读。

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 逐字直译 | 第 | 四 | 甲 | 子 | 戊 | 申 | 日 | 凶 |
| 当句读音 | ti⁶ | ɕi⁵ | ȶa:p⁷ | ɕi³ | mu⁶ | sən¹ | van¹ | ɕoŋ¹ |

这句的整句汉译是“在第四元，甲子和戊申这两个日子都属凶。”若想查其中某个字的其他读音或汉义，可用词条里的 `form_ids` 或句中每个字的 `form_id`，到单字表查同一 `id`。

## 1.0.0 版收录范围

`data/` 下各表均为 UTF-8 JSON Lines，每行一条记录。

| 查什么 | 记录数 | 内容 |
| --- | ---: | --- |
| [水书单字](data/characters.jsonl) | 1,835 | 各字形的读音与汉义 |
| [字头与异体](data/headwords.jsonl) | 471 | 各字头的正体、异体，以及读音与 584 个义项的对应关系 |
| [水书词语](data/terms.jsonl) | 818 | 词和短语的汉义、已有读音及所含水书字的顺序 |
| [水书句子](data/sentences.jsonl) | 4,680 | 逐字记录当句读音与直译，其中 4 条还在 `translation_zh` 栏收有项目自撰的整句汉译 |
| [汉水对照](data/chinese-sui.jsonl) | 11,675 | 按汉语词头或汉语拼音检索，查看已录入的水语音标与义项 |
| [方言调查词表](data/dialects.jsonl) | 10,057 | 按调查点收录的 9,991 条词汇、21 条短语和 45 条带汉译的口语例句 |
| [水语拉丁拼写](data/spellings.jsonl) · [维基词典改编表](data/spellings-wiki.jsonl) | 104 + 303 | 现代水语拼写、汉义与校对状态 |

## 比较三个村寨怎样说“雨”

在仓库根目录或解压后的词典目录，用 Python 3 运行下面的查询，即可从方言表取出三个调查点的记录。

```python
import json

with open("data/dialects.jsonl", encoding="utf-8") as records:
    for line in records:
        entry = json.loads(line)
        if entry["gloss_zh"] == "雨" and entry["site_code"] in {"SD", "PD", "BL"}:
            print(entry["site"], entry["text"])
```

| 调查点 | “雨”的记音 |
| --- | --- |
| 三洞中部 · 水根村（SD） | fən¹ |
| 潘洞 · 潘洞村（PD） | hwən¹ |
| 阳安 · 板良村（BL） | pjən¹ |

这三个点都把“雨”记为第 1 调，声母各不相同。比较其他词时，可一并查看调查点 `site`、土语分组 `variety` 和记音体系 `notation`。

## 怎样看校对状态

汉水对照表中有 82 条已核（`verified`）、2,701 条初稿（`draft`）、8,892 条待复核（`needs_review`）。可用 `review_status` 筛选，再看 `reviewed` 和 `pending` 确认哪些字段已经核过。水书句子还为每个字单列 `pending`。缺读音或汉义时该栏为 `null`，□ 表示该处字形待定。接入输入法时，按 `input_ready` 可筛出 566 条词语和 2,962 条水书句子。

水书字形的显示使用发布清单中登记的在线字体依赖。[Polar-shui 字体项目](https://github.com/njava/polar-shui) · [发布清单](manifest.json)

引用词典时请注明版本，并保留所用数据表的署名和许可。谨向水族社区、水书先生、抄本保存者、调查者、译注者和编辑者致谢。[许可范围](LICENSE.md) · [统一致谢](ACKNOWLEDGMENTS.md) · [文件校验值](SHA256SUMS)
