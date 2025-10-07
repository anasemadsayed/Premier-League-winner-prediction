# ⚽ Premier League Match Winner Prediction

> A machine learning project that predicts the outcomes of Premier League matches using a **Random Forest Classifier**. The model analyzes historical match data and team performance statistics to forecast whether the home team wins, away team wins, or if the match ends in a draw.

---

## 📋 Table of Contents

- [Description](#-description)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Installation](#-installation)
- [Usage](#-usage)
- [Model Performance](#-model-performance)
- [Project Structure](#-project-structure)
- [Future Improvements](#-future-improvements)
- [Contact](#-contact)

---

## 📖 Description

This project tackles the challenge of predicting football match outcomes by leveraging machine learning on historical Premier League data. The model uses various match statistics including goals scored, shots on target, distance, and team form (rolling averages over the last 3 matches) to make informed predictions.

### Key Highlights

- ✅ Predicts match outcomes: **Win**, **Loss**, or **Draw**
- ✅ Uses rolling statistics to capture team momentum and recent form
- ✅ Handles time-series data properly (no data leakage)
- ✅ Addresses class imbalance in win/loss predictions
- ✅ Achieves **~65% accuracy** with **57% precision** on the winning class

---

## ✨ Features

- 📊 **Data Preprocessing** - Handles missing values, encodes categorical variables, and engineers time-based features
- 🔄 **Rolling Averages** - Calculates team performance metrics over the last 3 games for better predictions
- 🌲 **Random Forest Classifier** - Robust model that handles non-linear relationships in sports data
- 📈 **Performance Metrics** - Comprehensive evaluation using accuracy, precision, recall, and classification reports
- ⚖️ **Class Imbalance Handling** - Acknowledges and addresses the imbalanced nature of win/loss outcomes
- 🎯 **Feature Engineering** - Creates meaningful features like venue codes, opponent codes, match timing, and rolling statistics

---

## 🛠️ Tech Stack

**Languages & Libraries:**

| Technology | Purpose |
|------------|---------|
| Python 3.11+ | Core programming language |
| pandas | Data manipulation and analysis |
| numpy | Numerical computations |
| scikit-learn | Machine learning models and metrics |
| matplotlib | Data visualization |
| seaborn | Statistical data visualization |

---

## 🚀 Installation

### Prerequisites

Make sure you have Python 3.11 or higher installed on your system.

### Step 1: Clone the Repository

```bash
git clone https://github.com/anasemadsayed/Premier-League-winner-prediction.git
cd pl-winner-prediction
```

### Step 2: Create a Virtual Environment (Optional but Recommended)

```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 💻 Usage

### Running the Notebook

1. **Launch Jupyter Notebook:**

```bash
jupyter notebook
```

2. **Open the notebook:**
   - Navigate to `pl-winner-prediction-using-classification-rf.ipynb`
   - Run all cells sequentially

### Quick Start Example

```python
import pandas as pd
from sklearn.ensemble import RandomForestClassifier

# Load your match data
matches = pd.read_csv("matches.csv", index_col=0)

# Prepare features
predictor = ["venue_code", "opp_code", "day_code", "hour"]
new_cols = ["gf_rolling", "ga_rolling", "sh_rolling", "sot_rolling", 
            "dist_rolling", "pk_rolling", "fk_rolling", "pkatt_rolling"]

# Train the model
rf_model = RandomForestClassifier(n_estimators=200, random_state=1)
rf_model.fit(train[predictor + new_cols], train["target"])

# Make predictions
predictions = rf_model.predict(test[predictor + new_cols])
```

### Example Output

```
Classification Report:
              precision    recall  f1-score   support

           0       0.67      0.89      0.76       172
           1       0.59      0.26      0.36       104

    accuracy                           0.65       276
   macro avg       0.63      0.57      0.56       276
weighted avg       0.64      0.65      0.61       276
```

---

## 📊 Model Performance

### Metrics

- **Accuracy:** 65.2%
- **Precision (Win class):** 57.4%
- **Precision (Loss class):** 67%
- **F1-Score:** 0.61 (weighted average)

### Key Insights

- The model performs better at predicting losses than wins
- Class imbalance exists: ~62.5% losses vs 37.5% wins in training data
- Rolling averages significantly improved prediction accuracy from 46.8% to 57.4%

---

## 📁 Project Structure

```
pl-winner-prediction/
│
├── pl-winner-prediction-using-classification-rf.ipynb  # Main Jupyter notebook
├── matches.csv                                         # Dataset (Premier League matches)
├── requirements.txt                                    # Python dependencies
├── README.md                                           # Project documentation
└── .gitignore                                          # Git ignore file
```

---

## 🔮 Future Improvements

Here are some exciting enhancements planned for this project:

- 🌐 **Live Data Integration** - Use APIs for real-time match predictions
- 🏥 **Player Data** - Include player injuries, suspensions, and form
- 📈 **Advanced Features** - Add expected goals (xG), shots on target, possession stats
- 🤖 **Model Experimentation** - Try XGBoost, LightGBM, and Neural Networks
- 🎨 **Web App Deployment** - Build an interactive dashboard using Streamlit or Flask
- ⚖️ **Better Class Balancing** - Implement SMOTE or class weights
- 📊 **More Visualizations** - Add feature importance plots and match prediction dashboards

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Contact

**Your Name**

- 💼 LinkedIn: [Your LinkedIn Profile](https://linkedin.com/in/yourprofile)
- 🐱 GitHub: [@yourusername](https://github.com/yourusername)
- 📧 Email: your.email@example.com
- 🌐 Portfolio: [yourportfolio.com](https://yourportfolio.com)

---

## 🙏 Acknowledgments

- Data source: Premier League historical match data
- Inspiration: Football analytics and sports prediction communities
- Special thanks to the scikit-learn and pandas teams for their amazing libraries

---

<div align="center">

**If you found this project helpful, please consider giving it a ⭐!**

Made with ❤️ and ☕

</div>