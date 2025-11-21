# Eectric Vehicle Buyer prediction Project

The goal of this project is to build a Machine Learning classification model that predicts whether a customer will purchase an Electric Vehicle based on their demographic, financial, and behavioral data.

The project includes:

Data preprocessing

Feature engineering

Exploratory data analysis

Model training (Logistic Regression, Random Forest, etc.)

Evaluation metrics

Final prediction API (optional Flask integration)

🎯 Objective

To understand customer behavior and help automotive companies identify the right potential EV buyers.

📂 Dataset

The dataset contains customer information such as:

Age

Annual Income

Occupation

Driving Range Requirement

Battery Capacity Preference

Environmental Awareness

Fuel Cost Sensitivity

Previous EV Experience

Target: EV_Purchase (1 = Will buy, 0 = Won't buy)

You can replace this with your actual dataset details if needed.

🔧 Technologies Used

Python

Pandas

NumPy

Scikit-Learn

Matplotlib / Seaborn

Flask / Streamlit (optional for deployment)

Jupyter Notebook

🏗️ Project Workflow
1️⃣ Data Preprocessing

Handling missing values

Encoding categorical variables

Scaling numerical features

Splitting data into train/test

2️⃣ Exploratory Data Analysis

Distribution plots

Correlation heatmap

Relationship between demographic factors & EV interest

3️⃣ Model Building

Models trained:

Logistic Regression

Random Forest

Decision Tree

Gradient Boost / AdaBoost

XGBoost (optional)

4️⃣ Evaluation Metrics

Accuracy

Precision, Recall, F1-Score

ROC-AUC Curve

Confusion Matrix

👉 Add your real metrics here if you have them.

🧠 Final Model

The best-performing model in this project was:

Random Forest Classifier (or the model you used)

Accuracy: XX%

Precision: XX%

Recall: XX%

F1 Score: XX%

(Add your actual values here.)

🚀 How to Run the Project
1. Clone the repository
git clone https://github.com/your-username/ev-buyer-prediction.git
cd ev-buyer-prediction

2. Create a virtual environment
python -m venv env
source env/bin/activate   # Linux/Mac
env\Scripts\activate      # Windows

3. Install dependencies
pip install -r requirements.txt

4. Run the notebook or script
jupyter notebook


or

python model.py

🌐 Optional: Run the Flask API
python app.py


Your API endpoint:

/predict   → takes customer data and returns prediction

📈 Future Enhancements

Integrate live EV market trends

Build a complete web dashboard

Improve model with neural networks

Deploy on AWS/GCP/Render

🧑‍💻 Author

Bharti Kushwaha
Data Science & Machine Learning Enthusiast
