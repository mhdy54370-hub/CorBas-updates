# CorBas: free corpus analysis software (Corpus Basra)

**CorBas** (*Corpus Basra*) is free corpus linguistics software for Windows, developed by **Muhammad Hussein Mahdi Mohsen** at the **University of Basrah** (College of Education for Human Sciences, Department of English). You load your own texts or PDF files, CorBas tags them, and you run concordance, frequency, keyness, collocation, dispersion, n-gram, semantic and topic analyses, then export the results to Word, Excel, CSV and images. It works offline: your texts never leave your computer.

- **Website:** https://mhdy54370-hub.github.io/CorBas-updates/
- **Download (Windows 10 and 11):** https://github.com/mhdy54370-hub/CorBas-updates/releases/latest
- **Web edition (limited, under development):** https://mhmmohsen1-corbas-frontend.hf.space/

![CorBas corpus analysis software](docs/CorBas.png)

## What you can do with CorBas

- **Concordance (KWIC)** by word, lemma, wildcard or CQL pattern, with part-of-speech, dependency and semantic tags in the search.
- **Annotation:** part-of-speech tags and lemmas (spaCy `en_core_web_lg`), dependency parsing, and USAS semantic fields (PyMUSAS).
- **Frequency lists and keyness:** log-likelihood, chi-square, Cramér's V and Bayes factors, against your own reference corpus or a built-in one.
- **Collocations:** 14 association measures (MI, t-score, log-likelihood, Dice, logDice, MI3 and others) and collocation networks in VOSviewer and CiteSpace styles.
- **Dispersion:** Juilland's D, Gries's DP and range, with a Word report that shows every formula step by step.
- **N-grams, word sketches** (grammatical relations scored by logDice), **semantic search** by meaning, and **topic discovery**.
- **Corpus building** from the web, and a **reference library** of ready corpora.
- **Reports and exports:** Word, Excel, CSV, PNG and SVG.

### Coming in version 1.2.5

- Tagging in 24 languages, and **Arabic** with clitic-aware tokens (Stanza).
- An optional AI assistant that drafts search queries and summarises concordance lines, with every quote checked against the lines.
- Topic word lists: the words and phrases your corpus uses for a topic, ranked by meaning.

## Install and use

1. Download the installer from the [latest release](https://github.com/mhdy54370-hub/CorBas-updates/releases/latest) and run it.
2. Load your texts (TXT or PDF) in the Input tab.
3. Choose an analysis tab: concordance, n-grams, keyness, dispersion, semantic fields, graphs.
4. Export the results.

CorBas checks for updates itself and installs them.

## بالعربية

كوربس (CorBas، اختصارًا لـ Corpus Basra) برنامج مجاني لتحليل المدونات اللغوية (لسانيات المدونات)، طوّره محمد حسين مهدي محسن في جامعة البصرة، كلية التربية للعلوم الإنسانية، قسم اللغة الإنجليزية. يحمّل المستخدم نصوصه أو ملفات PDF، فيوسمها البرنامج نحويًا ودلاليًا، ثم يجري عليها تحليلات الكشاف السياقي (KWIC) والتكرار والكلمات المفتاحية والمتلازمات اللفظية والتشتت والعناقيد اللفظية والبحث الدلالي، ويصدّر النتائج إلى Word وExcel. يعمل البرنامج على Windows دون اتصال بالإنترنت، فلا تغادر النصوص جهاز المستخدم. وتضيف النسخة 1.2.5 دعم اللغة العربية.

## Cite CorBas

If you use CorBas in your research, please cite it. GitHub's **Cite this repository** button (from [`CITATION.cff`](CITATION.cff)) gives APA and BibTeX. In APA style:

> Mohsen, M. H. M. (2026). *CorBas: Corpus analysis software* (Version 1.2.4) [Computer software]. University of Basrah. https://github.com/mhdy54370-hub/CorBas-updates

## Contact

Questions, feedback and academic enquiries: **corbas2026@gmail.com**

Muhammad Hussein Mahdi Mohsen, University of Basrah

*Keywords: corpus linguistics software, concordancer, KWIC, keyness, collocation, dispersion, POS tagging, USAS semantic tagging, text analysis, Arabic corpus analysis, University of Basrah.*
