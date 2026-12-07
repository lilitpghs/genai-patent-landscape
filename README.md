# Where Is Generative AI Patenting Heading in Europe?

Which generative AI areas are getting crowded, which are slowing down, and which companies are active in each? For this project I collected 8,944 European patent applications from the EPO (2018–2025), filtered them down to 4,444 generative AI patents, and used topic modelling (BERTopic and LDA) to find 20 themes and see how they changed after ChatGPT.

This kind of analysis is useful for R&D strategy, IP and competitive intelligence teams deciding where to invest or file patents, and for investors following where GenAI innovation is going.

Tools: Python (pandas, requests), EPO Open Patent Services API, BERTopic, Sentence-Transformers (PaECTER), UMAP, scikit-learn, gensim (LDA), spaCy, Matplotlib

Notebooks: [01 Extraction](https://nbviewer.org/github/lilitpghs/genai-patent-landscape/blob/main/notebooks/01_patent_extraction.ipynb) · [02 Preprocessing](https://nbviewer.org/github/lilitpghs/genai-patent-landscape/blob/main/notebooks/02_bertopic_preprocessing.ipynb) · [03 Topic analysis](https://nbviewer.org/github/lilitpghs/genai-patent-landscape/blob/main/notebooks/03_bertopic_analysis.ipynb) · [04 LDA vs BERTopic](https://nbviewer.org/github/lilitpghs/genai-patent-landscape/blob/main/notebooks/04_lda_and_comparison.ipynb)

## Key findings

After ChatGPT, patenting shifted towards language and software. Comparing 2023–25 with 2018–22, the biggest gains were in code generation and enterprise LLM tools (from 2.4% to 5.8% of patents), industrial automation (3.2% to 5.4%) and question answering, retrieval and summarisation (4.2% to 6.3%).

Some of the older GenAI themes lost share: speech recognition and synthesis (8.9% to 6.1%), manufacturing inspection (6.1% to 3.9%) and image processing with synthetic training data (6.1% to 4.0%). Their patent counts still grew though. Speech went from about 100 to 200 patents.

Most patents mix several themes. 78% of them have at least two themes that each cover 10% or more of the text. A generative model for medical images, for example, belongs both to a model theme and to a medical theme.

US companies file the most. The largest applicants are Google (364 applications), Microsoft (242), and Samsung and Philips (129 each), and 42% of all applications come from US applicants.

The preprocessing decided which model looked better. With text cleaned for LDA, BERTopic gave the weakest topics. When each model got its own preprocessing, BERTopic had better topic coherence than LDA and clearer themes.

![Fastest-growing and declining themes](figures/02_topic_trends.png)

## What this means

LLM-based software is now the crowded area. Code generation, enterprise LLM tools and question answering grew the fastest, with Microsoft and Google ahead and Palantir, SAP and Baidu close behind. A company filing here competes with many large players and needs narrow, specific claims.

Industry is starting to use GenAI. Industrial automation (Siemens, Rockwell, ABB) and wireless networks (Ericsson, Qualcomm, Nokia) are growing, so GenAI is moving from tech companies into engineering firms, where knowing the domain matters as much as the model.

Speech and inspection are maturing rather than disappearing. Their share fell, but their patent counts roughly doubled. A few established companies lead these themes (Google in speech, ASML and Fujifilm in inspection), so newcomers need a clear technical advantage.

Health is stable and specialised. Medical imaging (Philips, Siemens Healthineers) keeps about the same share and is held by a few medical technology companies.

US companies are growing their lead in Europe. Their share of applications went from 38% in 2018–22 to 43% in 2023–25, while Chinese, German and Japanese applicants lost a little.

### Main applicants in the fastest-growing themes

| Theme | Share 2018–22 | Share 2023–25 | Main applicants |
|---|---|---|---|
| Code generation & enterprise LLM tools | 2.4% | 5.8% | Microsoft (57), Palantir (18), SAP (15) |
| Industrial automation & engineering | 3.2% | 5.4% | Siemens (20), Rockwell Automation (14), ABB (11) |
| LLMs: QA, retrieval & summarisation | 4.2% | 6.3% | Microsoft (36), Google (32), Baidu (21) |
| Wireless communication (5G/CSI) | 3.7% | 5.3% | Ericsson (39), Qualcomm (24), Nokia (12) |
| Text-to-image & creative content | 3.2% | 4.8% | Google (28), Microsoft (19), Samsung (13) |

The counts are applications whose main theme is that topic, 2018–2025.

## The 20 themes

| Theme | Patents | Theme | Patents |
|---|---|---|---|
| ML model training & architectures | 377 | Manufacturing & defect inspection | 204 |
| Voice assistants & dialogue | 350 | Text-to-image & creative content | 204 |
| 3D scenes, depth & AR | 325 | Robotics & autonomous driving | 183 |
| LLMs: QA, retrieval & summarisation | 311 | Anomaly detection & predictive maintenance | 172 |
| Medical imaging (MRI/CT) | 302 | Faces & avatars | 154 |
| Image processing & synthetic training data | 299 | Wireless communication (5G/CSI) | 137 |
| Speech recognition & synthesis | 291 | Neural image & video compression | 127 |
| Code generation & enterprise LLM tools | 268 | Cybersecurity & adversarial attacks | 125 |
| Molecules, drugs & genomics | 235 | Industrial automation & engineering | 102 |
| Clinical data & physiological signals | 209 | Quantum & scientific computing | 69 |

Each patent is counted under its main theme. The words, typical patents and all numbers for each theme are in [`outputs/bertopic_final/topic_overview.csv`](outputs/bertopic_final/topic_overview.csv).

![Map of the patents](figures/05_topic_map.png)

## Why the preprocessing matters

An earlier version of this analysis cleaned the text the way LDA needs it (stopwords, verbs and named entities removed, all claims included) and gave the same text to BERTopic. That caused two problems.

First, the text didn't fit into the model. Sentence-transformer models only read the first 256 to 512 tokens. With all the claims included, 99.5% of patents were cut off and on average 82% of their text was never read. Title and abstract fit almost completely.

Second, BERTopic works on natural sentences. It embeds the meaning of the whole text, so stopwords should only be removed when the topic words are built, not before.

| BERTopic setup | NPMI coherence (higher is better) | Silhouette (higher is better) |
|---|---|---|
| Earlier pipeline (LDA-style text, all claims, MiniLM) | -0.138 | 0.069 |
| Title and abstract, MiniLM | -0.098 | 0.048 |
| Title and abstract, PaECTER (patent model) | -0.093 | 0.073 |

I chose the models by NPMI and not C_v. The two scores ranked the setups differently, and C_v is known to give high scores to words that rarely appear together.

LDA and BERTopic, each with its own preprocessing (same 4,444 patents, 20 topics):

| | BERTopic | LDA |
|---|---|---|
| NPMI (lemmatised text) | -0.046 | -0.056 |
| C_v (lemmatised text) | 0.460 | 0.399 |
| Topic diversity | 0.914 | 0.925 |
| Largest topic | 377 patents | 810 patents |

LDA gives broader topics. One general "image / scene / feature" topic has 810 patents, and left to itself LDA prefers only 8 topics.

## Data

All patents come from the European Patent Office. I ran the search in EP full-text search (EPAB) and downloaded the text through the Open Patent Services (OPS) API.

| Step | Applications |
|---|---|
| EPAB search results, published 2018–2025 (A1/A2) | 8,944 |
| With an abstract after download | 8,812 |
| Classified as generative AI (`core` 3,494 + `candidate` 1,005) | 4,499 |
| Final dataset (GenAI with abstract) | 4,444 |

About half of the final patents (2,139) are Euro-PCT applications, whose text is only published by WIPO. EPAB can't export that text, so I download it from the WO publication through OPS. Without this step these applications, many of them from US companies, would be missing. The patent texts are not in this repository, notebook 01 downloads them.

## Method

1. Search. A broad EPAB query that combines clear GenAI terms, ambiguous terms (GAN, transformer, prompt and others) only inside computing classes, and the CPC codes for generative AI. See the [query](query/epab_stage1_query.txt) and the [notes on how it was built](docs/query_design.md).
2. Download. Title, abstract, claims, CPC codes and applicants for every hit through the OPS API. Responses are cached, and the code renews the access token and slows down when OPS asks it to (about 41 requests per minute in practice).
3. Filter. Rules in notebook 01 label each patent `core`, `candidate` or `out` and save which rule matched.
4. Preprocess. Light cleaning for BERTopic; lemmatisation, stopwords, generic verbs and bigrams for LDA.
5. Choose the model. I compared 5 BERTopic setups, 7 topic counts and 3 random seeds on NPMI, C_v, silhouette and diversity. 20 topics gave the best NPMI while the topics still stayed distinct (diversity at least 0.90).
6. Analyse. Topic shares per patent, trends before and after ChatGPT, applicants and countries, a topic map and the comparison with LDA.

## Limitations

The GenAI filter was tested on examples, but I haven't measured its precision on a hand-labelled random sample. The `candidate` tier is the less certain one.

EP applications are published about 18 months after filing, so 2025 publications are mostly inventions from 2023–2024.

This only covers patenting at the EPO, not worldwide. China, the largest GenAI patent filer in the world, only shows up through the applications it files in Europe.

New terms (like "agentic") appear faster than a fixed query can include them.

The topic names are my own labels, based on each topic's words and typical patents. Someone else might name them differently.

The coherence gap between BERTopic and LDA is small on one of the scores, so the comparison also relies on reading the topics.

## Repository structure

```
├── notebooks/
│   ├── 01_patent_extraction.ipynb      # EPAB search, OPS download, GenAI filter
│   ├── 02_bertopic_preprocessing.ipynb # why the earlier BERTopic failed, 5 setups compared
│   ├── 03_bertopic_analysis.ipynb      # final 20 themes, trends, applicants, countries
│   └── 04_lda_and_comparison.ipynb     # LDA with its own preprocessing vs BERTopic
├── query/                  # the EPAB search query
├── epab_lists/             # EPAB search results (publication numbers)
├── docs/query_design.md    # how the query was built
├── figures/                # charts used in this README
├── outputs/                # topic tables, trends and model comparison
├── requirements.txt        # Python packages and versions
└── README.md
```

## How to run it

1. Install the packages (Python 3.11):
   ```bash
   pip install -r requirements.txt
   python -m spacy download en_core_web_sm
   ```
2. Get free OPS API keys at [developers.epo.org](https://developers.epo.org) and save them in `~/.ops_credentials`, outside the repository:
   ```
   OPS_KEY=your-key
   OPS_SECRET=your-secret
   ```
3. Open notebook 01, set `RUN_FETCH = True` and run it. The download takes about 11 hours, because OPS allows about 50 requests per minute. Every response is cached in `raw/`, so this only has to run once.
4. Run notebooks 02, 03 and 04 in that order. Notebook 02 takes 1–2 hours (75 BERTopic models), notebook 04 about 40 minutes.
