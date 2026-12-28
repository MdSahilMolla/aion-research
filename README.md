# aion-research

Research data for the manuscript:

> Md Sahil Molla. *No Retraining Required? A Qualitative Study of Business Trade-Offs and Sustainability Gaps in Adaptive AI Inference.* Manuscript in preparation.

The study is a qualitative document analysis of 35 public documents. It is written from the perspective of AION (Artificial Intelligence for Open-ended Nature), a project by the author on self-improving inference. AION motivates the study. No AION system or result is part of this data.

## Files

| File | Content |
|---|---|
| `data/corpus.csv` | The 35 documents in the corpus |
| `data/coding.csv` | The 88 coded evidence segments |

### `data/corpus.csv`

| Column | Meaning |
|---|---|
| `id` | Document identifier used in the paper. `T` technical paper, `E` environmental measurement or debate, `P` practitioner study, `V` provider documentation, `R` regulation or standard |
| `stratum` | Document type |
| `year` | Year used in the citation |
| `citekey` | Citation key in the manuscript |
| `title` | Title, sometimes shortened |
| `url` | Source, with the arXiv version where it applies |
| `accessed` | Access date |

### `data/coding.csv`

| Column | Meaning |
|---|---|
| `segment` | Segment identifier, `S001` to `S088` |
| `doc_id` | Document identifier, matches `id` in `corpus.csv` |
| `locator` | Place in the source. Page numbers are PDF pages of the version in `corpus.csv`; web pages are located by section |
| `paraphrased_evidence` | Paraphrase of the passage, not a quotation |
| `code` | One of 14 codes |
| `theme` | One of four themes |

## How the data was made

- The documents were chosen on purpose, not sampled at random. Segment counts do not show how common something is.
- An AI assistant (Claude, Anthropic) was used to find documents, extract and code passages, and propose themes. No independent second coder repeated the coding.
- Long documents were read selectively, not line by line.
- Provider web pages change often. The segments describe them as accessed on 29 December 2026.
- The source documents are not included. They belong to their publishers and can be found through the links in `corpus.csv`.
