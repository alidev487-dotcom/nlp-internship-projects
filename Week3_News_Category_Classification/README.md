# News Article Category Classification

Classifies news articles into six categories (politics, wellness, entertainment, business, tech, sports) from the headline and short description. Text is cleaned, lemmatized and turned into TF-IDF features, then three models are compared.

## Results

Test set of 16,817 articles (20%, stratified split):

| Model | Accuracy | Macro F1 |
|---|---|---|
| Multinomial Naive Bayes | 84.41% | 0.68 |
| Logistic Regression | 85.41% | 0.78 |
| **Linear SVM** | **86.98%** | **0.79** |

The classes are imbalanced, so macro F1 matters as much as accuracy. `TECH`, the smallest class, is the weakest with an F1 of 0.58.

![Confusion matrix](Screenshot/confusion_matrix.png)

## Data

The dataset is not in this repository because of its size (87 MB). Download `News_Category_Dataset_v3.json` from the News Category Dataset by Rishabh Misra on Kaggle (https://www.kaggle.com/datasets/rmisra/news-category-dataset) and put it in a `data` folder next to the notebook.

## Run

```
pip install pandas numpy nltk scikit-learn matplotlib seaborn jupyter
jupyter notebook Week3_News_Category_Classification.ipynb
```
