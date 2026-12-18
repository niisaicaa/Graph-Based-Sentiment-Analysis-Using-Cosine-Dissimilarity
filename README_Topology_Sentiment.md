# Graph-Based Sentiment Analysis Using Cosine Dissimilarity

A graph-based approach to exploring sentiment patterns in Indonesian YouTube comments through lexicon-based sentiment analysis, TF-IDF vectorization, K-Means clustering, and cosine dissimilarity.

## Overview

This project explores how Indonesian YouTube comments can be represented as points in a TF-IDF vector space and connected through a distance-based graph. Each comment is assigned a sentiment label, grouped into a cluster, and represented as a node. Two nodes are connected when the cosine dissimilarity between their TF-IDF vectors is at or below a selected threshold.

The project focuses on the mathematical use of similarity and distance to examine relationships between text data, rather than building a supervised sentiment-classification model.

### Language Scope and Adaptability

The current implementation uses Indonesian-language comments and Indonesian-specific resources, including a normalization dictionary, stopwords, a stemmer, and a weighted sentiment lexicon. However, the overall analytical workflow is not limited to Indonesian. The TF-IDF representation, cosine-dissimilarity calculations, clustering procedure, and graph-construction approach can be adapted to other languages. To do so, the language-dependent preprocessing resources and sentiment lexicon must be replaced or adapted for the target language.

## Objectives

- Collect public comments from a YouTube video using the YouTube Data API.
- Prepare Indonesian-language comments through text preprocessing.
- Identify positive, negative, and neutral sentiment using a weighted lexicon and valence shifters.
- Represent comments as TF-IDF vectors.
- Group comments within each sentiment category using K-Means.
- Construct and visualize an undirected graph based on pairwise cosine dissimilarity.
- Examine connected and isolated comments in the resulting graph.

## Methodology

### 1. Data Collection

Comments are collected using the YouTube Data API v3. The notebook is configured to retrieve up to 100 top-level comments from the selected video.

Each record contains the comment ID, author, comment text, like count, and publication timestamp.

### 2. Text Preprocessing

The preprocessing pipeline includes:

1. Text cleaning (removing URLs, HTML tags, and irrelevant characters).
2. Case folding.
3. Language detection and filtering for Indonesian comments.
4. Normalization using an Indonesian colloquial-to-standard word dictionary.
5. Typo correction using a custom dictionary.
6. Tokenization.
7. Stopword removal using Sastrawi stopwords and custom stopwords.
8. Stemming using the Sastrawi stemmer.

### 3. Lexicon-Based Sentiment Labelling

Sentiment is determined using a weighted positive-negative lexicon. The scoring procedure also considers valence shifters, including:

- **Negation:** reverses the polarity of a matched sentiment term when an odd number of negators is found in its scope.
- **Intensifiers:** increase the magnitude of a sentiment score.
- **Downtoners:** reduce the magnitude of a sentiment score.
- **Scope breakers:** split clauses around Indonesian contrastive conjunctions such as *tapi*, *tetapi*, and *namun*.

The final sentiment label is assigned from the total score:

- Positive, when the score is greater than zero.
- Negative, when the score is less than zero.
- Neutral, when the score is zero.

A subset of automatically assigned labels is also reviewed and corrected manually before the vector-space analysis.

### 4. TF-IDF Vectorization

The preprocessed comments are transformed into TF-IDF vectors using unigram features:

```python
TfidfVectorizer(
    ngram_range=(1, 1),
    min_df=1,
    norm="l2"
)
```

Each comment is represented as a vector in the resulting term space.

### 5. K-Means Clustering

K-Means is applied separately to positive, negative, and neutral comments. The notebook uses three clusters for each sentiment category (`k = 3`).

The clustering step uses the default K-Means objective in scikit-learn. Cosine similarity and cosine dissimilarity are then calculated between each comment vector and its assigned cluster centroid for further inspection.

### 6. Graph Construction using Cosine Dissimilarity

Each comment is represented as a vertex in an undirected graph:

\[
G = (V,E)
\]

The cosine similarity between two non-zero vectors \(x_i\) and \(x_j\) is:

\[
\operatorname{sim}(x_i,x_j)
=
\frac{x_i^\top x_j}
{\|x_i\|\,\|x_j\|}
\]

For this analysis, cosine dissimilarity is defined as:

\[
d_{\cos}(x_i,x_j)
=
1-\operatorname{sim}(x_i,x_j)
\]

An edge is added between two distinct comments when:

\[
(i,j)\in E
\quad\Longleftrightarrow\quad
d_{\cos}(x_i,x_j)\leq 0.85
\]

Therefore, a smaller cosine dissimilarity indicates greater similarity between the corresponding TF-IDF representations.

The graph layout is generated with NetworkX's spring layout. Node colors represent the combination of sentiment category and K-Means cluster. The resulting graph is used to inspect relationships among comments, including connected and isolated vertices.

## Results

The current notebook run reports the following results:

| Item | Result |
|---|---:|
| YouTube comments initially collected | 100 |
| Comments used in TF-IDF and graph analysis | 77 |
| TF-IDF vocabulary size | 438 |
| Sentiment categories | 3 |
| K-Means clusters per sentiment | 3 |
| Total K-Means clusters | 9 |
| Cosine-dissimilarity threshold | 0.85 |
| Graph vertices (comments) | 77 |
| Graph edges | 112 |
| Isolated vertices | 14 |

### Sentiment distribution

| Sentiment | Number of comments | Percentage |
|---|---:|---:|
| Positive | 48 | 62.3% |
| Negative | 18 | 23.4% |
| Neutral | 11 | 14.3% |
| **Total** | **77** | **100%** |

These values describe the current notebook run and may change when a different video or a new collection of comments is used.

## Repository Structure

```text
.
├── Code.ipynb
├── kamuskatabaku.xlsx
├── positive.tsv
├── negative.tsv
└── lexicon_1142_positif_negatif_bobot_baru.py
```

| File | Description |
|---|---|
| `Code.ipynb` | Main notebook containing data collection, preprocessing, sentiment analysis, TF-IDF, clustering, graph construction, and inference. |
| `kamuskatabaku.xlsx` | Dictionary used to normalize colloquial Indonesian words. |
| `positive.tsv` | Positive sentiment lexicon. |
| `negative.tsv` | Negative sentiment lexicon. |
| `lexicon_1142_positif_negatif_bobot_baru.py` | Python module containing the revised weighted positive and negative lexicon entries used by the notebook. |

## How to Run

The notebook is designed to run in Google Colab.

1. Open `Code.ipynb` in Google Colab.
2. Upload the supporting files (`kamuskatabaku.xlsx`, `positive.tsv`, `negative.tsv`, and `lexicon_1142_positif_negatif_bobot_baru.py`) to the Colab runtime.
3. Install the required libraries:

   ```bash
   pip install google-api-python-client langdetect Sastrawi pandas numpy matplotlib seaborn wordcloud nltk scikit-learn networkx scipy openpyxl
   ```

4. Enable YouTube Data API v3 in Google Cloud and provide an API key when prompted by the notebook.
5. Run the notebook cells in order.

The notebook currently stores uploaded support files and generated outputs under `/content/`. Update those paths if you run it in a different environment.

## Tools and Libraries

- Python
- Google Colab
- YouTube Data API v3
- pandas and NumPy
- Matplotlib and Seaborn
- WordCloud
- langdetect
- Sastrawi
- scikit-learn
- NetworkX
- SciPy
- openpyxl

## Limitations and Notes

- The current analysis uses comments collected from one YouTube video; the results should not be generalized to all YouTube users or public opinion.
- Lexicon-based sentiment labelling may fail to capture sarcasm, context, slang, and ambiguous expressions. Manual label correction is applied to a subset of comments.
- The value `0.85` is an exploratory graph threshold in the current implementation. Changing it can change the number of edges and connected components.
- K-Means cluster IDs are identifiers, not inherent semantic labels. Their interpretation requires examining the words and comments in each cluster.
- The quantity \(1-\text{cosine similarity}\), often called cosine distance in software libraries, is more precisely a **cosine dissimilarity** and does not satisfy the triangle inequality in general. It is therefore not a metric in the strict mathematical sense. The graph construction here uses it as a pairwise dissimilarity measure.

## Possible Improvements

- Compare different distance or dissimilarity measures, such as angular distance and Euclidean distance on normalized TF-IDF vectors.
- Evaluate the sensitivity of graph structure to different thresholds.
- Analyze connected components, degree distribution, and other graph properties.
- Evaluate clustering quality and inspect cluster contents before assigning interpretations.
- Expand the dataset to multiple videos and compare the resulting graph structures.

## Data Source

Comments are collected from the YouTube video configured in the notebook through the YouTube Data API. The video ID can be changed in the data-collection cell. [Open the video configured in the notebook](https://www.youtube.com/watch?v=E_6lYArVxYI).
