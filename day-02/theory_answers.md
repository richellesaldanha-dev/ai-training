Day 2 Assignment: Bonus Reflection Questions

Q1: What is the difference between IndexFlatL2 and IndexFlatIP in FAISS? When would you use each?
  IndexFlatL2 (Euclidean Distance): Measures the straight-line distance ($L_2$ norm) between two vectors in vector space. A smaller score (closer to 0.0) indicates higher similarity.
  When to use: When vector magnitude matters (such as image embeddings or spatial features), or when vectors have already been $L_2$-normalized and you want standard Euclidean distance ranking.
  IndexFlatIP (Inner Product / Dot Product): Computes the dot product ($\mathbf{a} \cdot \mathbf{b}$) between two vectors. A larger score indicates higher similarity.
  When to use: Directly for Cosine Similarity when vectors are $L_2$-normalized (since the dot product of two unit vectors equals their exact cosine similarity), or for recommendation/dense retrieval models trained specifically on dot-product alignment.



Q2: Why do we normalise embeddings before adding to FAISS when we want cosine similarity?

  Removes text-length bias: Raw embeddings vary in magnitude depending on sentence length or word frequency. Cosine similarity measures only the angle (direction) between vectors, ignoring their length.
  Mathematical equivalence: When every vector is scaled to unit length ($\|\mathbf{v}\|_2 = 1$) via faiss.normalize_L2(), squared Euclidean distance ($L_2^2$) and Inner Product ($IP$) become strictly linked to Cosine Similarity:
  $$\|\mathbf{a} - \mathbf{b}\|_2^2 = 2 - 2\cos(\theta) \quad \text{and} \quad \mathbf{a} \cdot \mathbf{b} = \cos(\theta)$$
  Therefore, searching for the smallest $L_2$ distance (or largest Inner Product) on normalized vectors produces the exact same ranking as true Cosine Similarity.

Q3: FAISS uses ANN (Approximate Nearest Neighbour) search. What does "approximate" mean here and why is it acceptable?
  What "approximate" means: Instead of exhaustively comparing a query vector against every single stored vector (exact brute-force search, $O(N)$), ANN algorithms (such as HNSW or IVF) organize vectors into clusters or navigable graphs and inspect only the most promising neighborhoods. This trades a tiny fraction of theoretical recall (e.g., 98–99% accuracy instead of 100%) for dramatically faster query speed.
  Why it is acceptable:
  1. Massive latency reduction: Searching millions of high-dimensional vectors drops from seconds to milliseconds.
  2. High-dimensional redundancy: Embedding vectors are already continuous approximations of human language; a 99% nearest neighbor almost always carries the same semantic meaning as the exact #1 neighbor, making the difference imperceptible in downstream RAG or search applications.