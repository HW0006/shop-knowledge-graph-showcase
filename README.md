# Three messy pages, one clear map

**English** | [繁體中文](README.zh-TW.md)

Online stores describe the same product in different, messy ways. I built a program that turns their pages into one map of products, brands and companies (a **knowledge graph**), then tested whether the map helps an AI answer questions.

![Hand-drawn whiteboard. Three stores describe the same headphones differently, and one has the weight wrong. They are merged into one product, Okaro Moro 2, then connected to its brand, the brand's owner, a cable that works with it and the cheapest store. On 120 questions the map got 114 right, searching the pages 109, reading every page 108, and unmerged records 104.](images/whiteboard-en.png)

This page is a summary. The code is in a private repository. **I'm happy to walk through it live.**

## Results

I asked the same AI model (Claude Haiku 5.5) the same 120 questions in English and Traditional Chinese, changing only the information it was given. The test pages were not used while I wrote the code.

| What the AI was given | Correct | Cost per 1,000 questions |
| --- | --- | --- |
| **The knowledge graph** | **114 of 120** | **$0.60** |
| Page search | 109 of 120 | $5.56 |
| Every page at once | 108 of 120 | $1.03 |
| The same facts, not merged | 104 of 120 | $1.38 |

- **Merging and connecting clearly helped:** 8 points better than the same facts left unmerged (95% interval: 2 to 16).
- **The lead over plain pages is not proven.** It is 4 to 5 points, which could be chance.
- **It was the cheapest per question,** about 9 times cheaper than page search. Building the graphs cost $0.21 once, which is not in the table.
- **Spotting duplicates:** it found 408 of 448 pairs of pages about the same product, with 12 wrong matches. Matching by name alone found 314, with 62 wrong.

## Limits

- The stores and products are made up, so that every right answer is known. Real pages are messier.
- It is small: 349 pages and 93 products. It is not built for the whole web.
- One AI model, and each question was asked once.
- Page search first scored 103. One Chinese question could be read two ways, and search was marked wrong for answers that fit the other reading. I found this after the test and counted those answers as correct.

**Built with:** Python, SQLite and the Claude API.

© 2026 Heidi Wang. All rights reserved.
