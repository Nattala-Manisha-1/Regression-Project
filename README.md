Goal Achievement Predictor

This project predicts the likelihood of achieving personal goals based on lifestyle and work-related factors using a Linear Regression model.

📌 Overview

Generates a synthetic dataset with 500 samples for analysis.

Factors: Work hours, sleep, consistency, dedication, distractions, stress, focus, and goal clarity.

Model: Linear Regression

Evaluation: Mean Squared Error (MSE) and R² Score.

📂 Dataset

Automatically generated dataset with realistic ranges for all factors.

Target: Goal_Achievement_Score (0–100 scale).

⚙️ Tech Stack

Python

Pandas, NumPy

Scikit-learn

Matplotlib

🧠 Workflow

Generate synthetic dataset.

Preprocess data with feature scaling.

Split into training and test sets.

Train Linear Regression model.

Evaluate using MSE and R² Score.

Visualize predictions.

🚀 How to Run
# Install dependencies
pip install -r requirements.txt

# Run the project
python predictor.py

📊 Results

Mean Squared Error (MSE): Displayed after training

R² Score: Displayed after evaluation

Scatter plot for actual vs predicted scores.

🔮 Future Improvements

Integrate real-world dataset.

Add advanced ML models (Random Forest, Gradient Boosting).

Deploy using Flask or Streamlit.
