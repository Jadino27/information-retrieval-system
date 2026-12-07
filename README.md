<div align="center">

# 🔎 Information retrieval system from scratch

**A search engine written from scratch in Python: preprocessing, inverted index, DAAT query processing and TF, TF-IDF and BM25 scoring, evaluated on TREC Core 2018.**

[**Notebook**](information_retrieval_system.ipynb) · [Open in Colab](https://colab.research.google.com/github/Jadino27/information-retrieval-system/blob/main/information_retrieval_system.ipynb) · [Results](#results) · [Figures](#figures) · [Run it](#run-it)

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-Porter_stemmer-154F5B)
![ir_measures](https://img.shields.io/badge/ir__measures-evaluation-4B8BBE)
![PyTerrier](https://img.shields.io/badge/PyTerrier-baseline-6A1B9A)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

![BM25 vs TF-IDF vs TF](docs/images/metrics_bm25_tfidf_tf.png)

</div>

Project of the *Multimedia Information Retrieval* course, University of Pisa (2024/25). BM25 gives the best results
of the three scoring functions, and it is on par with PyTerrier's BM25. Comments in the notebook are in Italian.

## What's inside

| Step | What the notebook does |
|---|---|
| **Dataset** | Washington Post v2 with the TREC Core 2018 topics and qrels (`ir_datasets`, `wapo/v2/trec-core-2018`): 595,037 articles, 50 queries, relevance 0 / 1 / 2 |
| **Preprocessing** | lower case, HTML tag and punctuation removal, regex tokenizer (acronyms, numbers, URLs, hashtags, dates), NLTK English stopwords, Porter stemmer |
| **Inverted index** | lexicon `term -> [term_id, df, cf]`, posting lists of doc ids and frequencies, document index; WaPo UUIDs are mapped to increasing integer ids so posting lists stay sorted for DAAT. Indexed fields: title, kicker, author and paragraphs (or body). 520,322 terms, average document length 299.7 tokens |
| **Query processing** | document-at-a-time (DAAT) traversal with a heap-based top-k queue, top 1000 per query, run files in TREC format |
| **Scoring** | TF `1 + log(tf)`, TF-IDF `(1 + log(tf)) * idf`, BM25 with `k1 = 1.2`, `b = 0.75` |
| **Evaluation** | `ir_measures`: P@5, P@10, nDCG@10, AP, RR, Bpref (also with `rel=2`) and Judged@10; per-query density histograms and Wilcoxon signed-rank tests |
| **Baseline** | PyTerrier BM25 on an index of the full documents, compared with our BM25 on the reduced fields |

```mermaid
flowchart LR
    A[WaPo v2 articles] --> B[preprocess] --> C[inverted index]
    Q[TREC Core 2018 topics] --> B2[preprocess] --> D[DAAT top-k]
    C --> D --> E[TF / TF-IDF / BM25 runs] --> F[ir_measures + Wilcoxon]
    G[PyTerrier BM25 run] --> F
```

## Results

Mean over the 50 queries, as printed in the notebook (higher is better).

| Metric | BM25 | TF-IDF | TF | PyTerrier BM25 |
|---|---:|---:|---:|---:|
| P@5 | 0.436 | 0.432 | 0.348 | 0.460 |
| P@10 | 0.408 | 0.370 | 0.306 | 0.392 |
| nDCG@10 | 0.378 | 0.340 | 0.282 | 0.353 |
| AP | 0.190 | 0.162 | 0.122 | 0.225 |
| AP (rel=2) | 0.164 | 0.135 | 0.100 | 0.165 |
| RR (rel=2) | 0.493 | 0.406 | 0.381 | 0.453 |
| Bpref | 0.255 | 0.239 | 0.219 | 0.280 |
| Judged@10 | 0.964 | 0.844 | 0.730 | 0.906 |

- **BM25 vs TF**: BM25 is better on almost every metric, and the Wilcoxon test finds the difference significant
  (p ≤ 0.05) on 9 of 11 metrics, including nDCG@10, AP and P@10.
- **BM25 vs TF-IDF**: BM25 is ahead on the means, but only AP (rel=2) and Judged@10 are significant.
- **BM25 vs PyTerrier**: no metric differs significantly, although our index holds fewer fields than PyTerrier's.
- Average time per query on Colab: TF 194 ms, TF-IDF 224 ms, BM25 269 ms.

## Figures

| Our BM25 vs PyTerrier BM25 | Wilcoxon p-values |
|---|---|
| ![BM25 vs PyTerrier](docs/images/bm25_vs_pyterrier.png) | ![Wilcoxon p-values](docs/images/wilcoxon_pvalues.png) |

| nDCG@10 per query: BM25 vs TF | nDCG@10 per query: BM25 vs PyTerrier |
|---|---|
| ![nDCG@10 BM25 vs TF](docs/images/ndcg10_bm25_vs_tf.png) | ![nDCG@10 BM25 vs PyTerrier](docs/images/ndcg10_bm25_vs_pyterrier.png) |

The two histograms are outputs of the notebook (dashed lines are medians). The bar charts and the p-value grid are
drawn from the tables and Wilcoxon results printed in the notebook.

## Built with

Python, NLTK, `ir_datasets`, `ir_measures`, PyTerrier, pandas, SciPy, seaborn and matplotlib, `gdown`, Google Colab.

## Run it

The notebook is written for Google Colab. It downloads prebuilt indexes and precomputed results from Google Drive with
`gdown`, so you can skip the long steps (index construction and query runs). Run it top to bottom. The Washington Post
collection (TREC News Track) is free but needs a license request.

## Credits

Berti and Jad Mahmoud, *Multimedia Information Retrieval*, University of Pisa, 2024/25.
