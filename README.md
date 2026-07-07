# Churn-prediction-ANN-classification

Bank Customer Churn Prediction 🏦

A machine learning project that predicts whether a bank customer is likely to churn, built using an Artificial Neural Network (ANN) and deployed with Streamlit.

🔗 Live App: https://churn-prediction-ann-classification-37faoc729e99f5mzy9pfqm.streamlit.app/


Overview :
Predicts customer churn probability based on features like credit score, geography, age, balance, and account activity.


How it works: 
```
-Preprocessed data with OneHotEncoder/LabelEncoder for categorical features and StandardScaler for numerical ones
-Built an ANN using Keras/TensorFlow
-Tuned hyperparameters with GridSearchCV + KerasClassifier
-Used early stopping during training to prevent overfitting
-Deployed the trained model on Streamlit Cloud
```

Tech Stack: 
Python · TensorFlow/Keras · Scikit-learn · Pandas · Streamlit


Run locally: 
```
git clone https://github.com/munjeshivika-ui/Churn-prediction-ANN-classification.git
cd Churn-prediction-ANN-classification
pip install -r requirements.txt
streamlit run app.py 
```
Results :
Achieved 85.8% accuracy on the test set.
