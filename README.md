\# Binary Sentiment Classification – IMDB Reviews



\## Project Overview



This project implements a binary classification model using a linear family of models on the IMDB Movie Reviews dataset.



The goal of this lab was to:



\- Work with Python, Jupyter Notebook, and tensors

\- Perform feature engineering

\- Implement a linear classification model

\- Define and apply a loss function

\- Split data into training and test sets

\- Generate and evaluate multiple parameter sets

\- Identify the best-performing models



This project emphasizes understanding feature engineering versus end-to-end learning.



---



\## Dataset



Dataset Used: \*\*IMDB Movie Reviews Dataset (50,000 reviews)\*\* from Kaggle



\- Binary sentiment labels:

&nbsp; - `positive → 1`

&nbsp; - `negative → 0`



For this lab:

\- 15,000 reviews were randomly sampled

\- Saved as: IMDB15000.csv





This dataset is included in the repository as required.



---



\## Feature Engineering



Instead of using deep learning or end-to-end training, meaningful numeric features were manually extracted from each review.



\### Features Used (8 in Total)



1\. Count of negative words  

2\. Negative word ratio  

3\. Count of positive words  

4\. Positive word ratio  

5\. Presence of negation words ("not", "never", "didn't", "isn't")  

6\. Number of exclamation marks  

7\. Number of question marks  

8\. Number of uppercase words  



These engineered features allow the use of a linear classification model.



\### Feature Engineering vs End-to-End Learning



\- Feature engineering requires manually selecting meaningful patterns from the data.

\- End-to-end learning allows a model to automatically learn representations directly from raw inputs.

\- This project focuses on manual feature engineering to understand how models use structured numeric inputs.



---



\## Model



A linear family of models was assumed:



y\_hat = sigmoid(Xw)



Where:

\- `X` = feature matrix

\- `w` = parameter vector

\- `sigmoid` = activation function



---



\## Loss Function



Binary Cross-Entropy Loss was implemented:



\\\[

Loss = - mean(y log(\\hat{y}) + (1 - y) log(1 - \\hat{y}))

\\]



All mathematical computations were performed using \*\*PyTorch tensors\*\*, as required.



---



\## Train/Test Split



The dataset was split into:



\- 80% Training Set

\- 20% Test Set



Each model was evaluated on both sets to compare performance and reduce overfitting risk.



---



\## Random Parameter Generation



\- 10,000 random parameter sets were generated

\- Saved in: randomParameterSets.csv





Each parameter set represents a different possible linear model.



---



\## Model Evaluation



For each of the 10,000 parameter sets:



\- Training loss was computed

\- Test loss was computed

\- Models were sorted by lowest test loss



Outputs:



\- Top 5 best-performing models displayed in the notebook

\- Top 1000 models saved in: BestModelPerformance.csv





---



\## Repository Structure:



IMDB Dataset.csv # Original dataset (50,000 reviews)

IMDB15000.csv # Sampled dataset (15,000 reviews)

randomParameterSets.csv # 10,000 generated parameter sets

model\_performance.csv # Top 1000 model performances

ExtractingFeatures.ipynb # Full implementation notebook

README.md # Project description







---



\## How to Run



1\. Install required packages:

pip install pandas torch



2\. Open Jupyter Notebook:

jupyter notebook



3\. Run all cells in:

ExtractingFeatures.ipynb







---



\## Key Learnings



\- Practical implementation of feature engineering

\- Implementing binary cross-entropy loss manually

\- Working with tensors for mathematical computation

\- Understanding train/test data separation

\- Comparing feature engineering with end-to-end learning



---



\## Technologies Used



\- Python

\- Jupyter Notebook

\- Pandas

\- PyTorch (Tensors)



---



\## Author



Elizabeth Avevor  

Deep Learning Lab 1





















