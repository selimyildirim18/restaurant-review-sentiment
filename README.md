# Restaurant Review Sentiment Analysis

TF-IDF and a neural network classify restaurant reviews as positive or negative.

## Dataset
`restaurant.csv` (Yelp reviews, not included).

## Results
| Model | Test accuracy | Negative F1 | Positive F1 |
|---|---|---|---|
| Neural network on TF-IDF | 0.92 | 0.81 | 0.95 |

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook sentiment_analysis.ipynb
```
