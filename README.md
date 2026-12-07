# Information retrieval system from scratch

Project of the *Multimedia Information Retrieval* course, University of Pisa (2024/25), by Berti and Jad Mahmoud.

[`information_retrieval_system.ipynb`](information_retrieval_system.ipynb) builds a search engine from scratch: text preprocessing, inverted index, and TF, TF-IDF and BM25 scoring. It is evaluated with `ir_measures` (P@k, nDCG@10, AP, RR, Bpref), the scoring functions are compared with the Wilcoxon test, and the results are checked against PyTerrier. BM25 gives the best results. Comments are in Italian.

The notebook is written for Google Colab. It downloads prebuilt indexes and precomputed results from Google Drive with `gdown`, so you can skip the long steps. Run it top to bottom.
