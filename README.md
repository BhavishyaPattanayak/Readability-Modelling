# Modeling Human Reading Effort in Text

This project explores sentence-level readability prediction using both traditional linguistic features and modern transformer-based embeddings.

## Approach
- Extracted surface features (sentence length, average word length)
- Generated semantic embeddings using `all-MiniLM-L6-v2`
- Trained regression models to predict readability scores

## Results
- Baseline (surface features): MSE ≈ 0.82  
- Embedding model: MSE ≈ 0.48  
- Improvement: ~34%

## Key Insight
Simple surface-level features are insufficient for modeling reading difficulty.  
Semantic representations significantly improve predictive performance.

## Tech Stack
- Python
- scikit-learn
- sentence-transformers
- pandas, numpy