# How the GenAI patents were collected

## Data source

I searched for the patents in the EPO's EP full-text search (EPAB), edition 2026/47
([data.epo.org/expert-services](https://data.epo.org/expert-services/)), and downloaded their text
through the EPO's Open Patent Services (OPS) API.

EPAB has the full text of all European A and B publications. Looking only at EP applications means
all patents went through the same examination rules, and the same invention isn't counted at several
patent offices.

EPAB can search English titles, abstracts and claims separately (`TIEN`, `ABEN`, `CLEN`), supports
ordered and unordered proximity (`+nw`, `/nw`) and can search CPC codes.

The database edition is fixed, so the search can be repeated. The query, edition and hit counts are
listed here, and the result lists are in [`epab_lists/`](../epab_lists).

I use OPS for the text because EPAB only lets you download publications as PDF, and the text of
Euro-PCT applications that come from WIPO can be searched but not downloaded (EPAB user manual,
section 12.2). OPS returns structured XML for both EP and WO publications. Without it, applications
filed through the PCT route, often by US companies, would just disappear from the data. In an earlier
version of this project that removed about 40% of the applications.

## Two steps: a broad search, then rules

There is no single patent class for generative AI. CPC G06N 3/0475 (generative networks) is fairly
new, and before it existed generative models were classified under general neural network groups.
GenAI patents are also spread over image, speech, text, health and other fields. A keyword search
alone misses unusual wording, and a classification search alone misses older patents and patents
classified by their application area. Like WIPO's *Generative AI patent landscape report* (2024) and
the OECD's AI patent work (Baruffaldi et al., 2020), I combine both, in two steps.

First, a broad EPAB query collects every EP application that might be about GenAI
([`query/epab_stage1_query.txt`](../query/epab_stage1_query.txt)). The goal here is to miss as little
as possible.

Second, rules in [notebook 01](../notebooks/01_patent_extraction.ipynb) read the title, abstract and
claims, label each patent `core`, `candidate` or `out`, and save which rule matched. This removes the
false hits.

This way the definition of a GenAI patent is written down in code, can be changed and rerun, and the
numbers show what each step does.

### Parts of the query

The query has three parts, joined with OR.

1. Clear GenAI terms, searched in all fields: generative model/network/AI, GAN phrases, VAE,
   denoising/latent/stable diffusion, LLM, large language model, GPT, ChatGPT, foundation model,
   normalizing flows, NeRF, text-to-image/video/speech and retrieval-augmented generation. These name
   generative models or tasks directly and rarely appear outside GenAI.
2. Ambiguous terms, only inside computing CPC classes (G06N, G06F, G06T, G06V, G10L, G16H/B/C,
   H04N): gan/gans, vae, transformer*, autoencod*, language model, prompt*, diffusion model and
   synthesis. They matter for GenAI but mean other things elsewhere, like GaN (gallium nitride),
   power transformers, chemical synthesis or physical diffusion.
3. CPC codes alone: G06N 3/0475 (generative networks), G06F 40/56 (natural language generation) and
   G10L 13 (speech synthesis). This finds patents that an examiner classified as generative even when
   the wording is unusual.

### Choices in the query

I only search the English title, abstract and claims, not the description. Descriptions often list
technologies as background ("the network may be a CNN, an RNN, a GAN...").

Phrases are written as proximity searches. EPAB turns quoted phrases into loose proximity, and in a
test `"image to image"` alone matched 165,677 documents. So phrases are written as ordered proximity
with small windows, for example `text +1w to +1w image*`.

Truncation (`*`, `?`, `#`) covers different word forms and spellings (auto-encoder,
normalising/normalizing).

Only kinds A1 and A2 are included, so each application appears once and the later B (grant)
document isn't counted again.

The period is publications from 2018-01-01 to 2025-12-31. This covers the time since transformers
and leaves enough years on both sides of ChatGPT (November 2022). Full dates are needed, because in
EPAB a bound written only as `2025` means 2025-01-01.

EPAB reads the query from left to right, so every part is in brackets. The query has to be on one
line, line breaks caused syntax errors.

## Result

| Step | Applications |
|---|---|
| EPAB hits (edition 2026/47) | 8,944 |
| With an abstract from OPS | 8,812 |
| Classified `core` / `candidate` / `out` | 3,494 / 1,005 / 4,445 |
| Final dataset (`core` and `candidate`, with abstract) | 4,444 |

## Limitations

I checked the rules on examples and on the earlier dataset, but I haven't labelled a random sample
by hand to measure precision. The `candidate` tier is the less precise one.

New terms like "agentic" or "world model" appear faster than a fixed query can include them. The CPC
part of the query helps a bit with this.

Only English fields are searched, so applications without English text may be missing.

EP applications are published about 18 months after the priority date, so 2025 publications are
mostly inventions from 2023–2024.

The results describe patenting at the EPO, not GenAI patenting worldwide.
