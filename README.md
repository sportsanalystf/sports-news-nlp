# The Scoreboard, the Training Room, and the Courtroom
### Topics and tone in 30,000 sports news stories (AG News, 2004–05)

**Faizan Khan** · University of Virginia · NLP and Generative AI, Final Project

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sportsanalystf/sports-news-nlp/blob/main/Khan_Faizan_Final_Project.ipynb)

Sports journalism is often pictured as wall-to-wall highlights, but much of it is about contracts, injuries and courtrooms. This project takes the Sports class of AG News from raw text to insight with a classic NLP toolkit and asks three questions:

1. What does sports news actually talk about?
2. Is that coverage organized into a few broad themes, or many separate ones?
3. Does a story's tone depend on the sport, or on the kind of story it is?

## Key findings

- **About a quarter of sports news is not about games.** LDA finds 12 topics: 8 sports or events and 4 off-field topics (contracts, league business, injuries, scandal and discipline).
- **Sports news is a set of vocabulary "islands".** Articles are 3× more similar within a topic than across topics. PCA has no dominant direction (PC1 explains 0.52% of the variance), and t-SNE and word2vec show each sport in its own region.
- **Tone: title stories are upbeat, scandal stories are negative.** This holds even after removing the words that define those topics. The effects are small, though: story type and sport each explain only about 3–4% of the variation in tone.
- **General sentiment tools misread sports language.** "United", "Champions", "Grand Slam" and "fired a 68" fool VADER. Neutralizing 12 jargon words changed 14% of scores.

| LDA topics | t-SNE map |
|---|---|
| ![LDA topics](figures/fig16_lda_topics.png) | ![t-SNE](figures/fig29_tsne.png) |

| Tone by story type | Robustness: topic-defining words removed |
|---|---|
| ![Tone](figures/fig37_tone_kde.png) | ![Check](figures/fig43_topic_word_check.png) |

## Methods

| Step | What it does |
|---|---|
| Exploration | Audit the raw text for HTML debris, bylines, duplicates and accents before cleaning |
| Cleaning & annotation | Fix debris, drop 239 near-duplicates; tokenize, POS-tag, lemmatize, remove stopwords (NLTK) |
| TF-IDF | 10,000 articles × 8,346 unigrams and bigrams |
| Topic modeling | LDA (k = 12), with a stability check across random seeds and a topic network |
| Similarity & clustering | Cosine similarity, k-means on LSA vectors, hierarchical clustering (dendrogram) |
| Dimensionality reduction | PCA and t-SNE |
| Word embeddings | Word2vec on all 29,761 articles: neighbors, analogies, maps |
| Sentiment | VADER with a sports-jargon audit; topic-word removal check; sport × story-type comparison; hand-label validation |

## Repository contents

```
├── Khan_Faizan_Final_Project.ipynb   # full analysis, runs top to bottom (~5 min)
├── Khan_Faizan_Final_Report.pdf      # 2-page report (12 pt, 1-inch margins) + figures
├── Khan_Faizan_Final_Report.docx     # editable version of the report
├── figures/                          # all 44 figures produced by the notebook
├── requirements.txt
└── README.md
```

## How to run

**Colab:** click the badge above, then **Runtime → Restart session and run all**.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook Khan_Faizan_Final_Project.ipynb
```
All downloads (AG News from Hugging Face, NLTK resources) happen inside the notebook. Every random step uses `SEED = 42`.

## Data and license

The Sports class of **AG News** (Zhang, Zhao & LeCun, 2015), loaded from the Hugging Face Hub as [`fancyzhx/ag_news`](https://huggingface.co/datasets/fancyzhx/ag_news). The dataset card lists no formal license; the original AG corpus is shared for non-commercial academic research, which is how it is used here.

## Limitations

The snippets are short (about 36 words) and undated. LDA topics shift with the random seed, especially the off-field topics. The jargon fix is word-based and was chosen on this data. The original scraper deleted accented letters (e.g. "Hernndez").
