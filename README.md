## This project is to help  myself understand thresholds better with simple evaluation exercises

It evaluates multiple decision thresholds for converting predicted probabilities into binary classifications. 
We have used some thresholds other than the default '0.5' default, some that improve recall and some that improve F1-score

### Evaluated Thresholds

- **Default (0.5)**  
  Standard cutoff used in most classifiers.

- **Youden’s J**  
  Selects the threshold that maximizes:  
  `TPR - FPR`  
  Useful for balancing sensitivity and specificity.

- **Best F1 Score / PR Curve**  
  Selects the threshold that maximizes the F1 score, providing a balance between precision and recall.


### Firstly, preprocessing and other necessary measures were taken to ensure dataframe values were scaled for convergence in logreg.


### Comparison was then run for both a simple logistic regression and a sequential feedforward( Keras). Below is the comparison results. 
  <img width="2198" height="1712" alt="model_comparison" src="https://github.com/user-attachments/assets/da8c5124-b272-4452-b876-c92890dfa3c5" />


  ### All other metrics including separate confusion matrices and threshold-wise performance can be found in the ipynb.


Dataset from : https://www.kaggle.com/datasets/deepcontractor/smoke-detection-dataset  

