# 📱 Google Play Password Manager App - Review Analysis

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Pandas](https://img.shields.io/badge/Pandas-1.5+-green.svg)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📌 Project Overview

> **A comprehensive Exploratory Data Analysis (EDA) project analyzing user reviews from a Password Manager application on Google Play Store. This beginner-friendly analysis uncovers user sentiment patterns, engagement metrics, and developer response effectiveness.**

---

## 🎯 Objectives

- 📊 **Understand user satisfaction** through rating distribution analysis
- 💬 **Analyze engagement patterns** via thumbs-up metrics
- 📅 **Identify temporal trends** in user reviews over time
- 🔄 **Evaluate developer responsiveness** to user feedback
- 🏷️ **Categorize reviews** into positive, neutral, and negative sentiments

---

## 📁 Dataset Information

| Feature | Description |
|---------|-------------|
| **Source** | Google Play Store Reviews |
| **Total Records** | 276 reviews |
| **Time Period** | 2019 - 2024 |
| **Language** | English (US) |

### 📋 Dataset Columns

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| `review_id` | String | Unique identifier for each review |
| `user_name` | String | Name of the reviewer |
| `review_title` | String | Title of the review |
| `review_description` | String | Full review text |
| `rating` | Integer | Star rating (1-5) |
| `thumbs_up` | Integer | Number of helpful votes |
| `review_date` | DateTime | Date of review submission |
| `developer_response` | String | Developer's reply to review |
| `developer_response_date` | DateTime | Date of developer response |
| `appVersion` | String | App version at time of review |
| `language_code` | String | Language code of review |
| `country_code` | String | Country code of reviewer |

---


## 🛠️ Technologies Used

| Library | Purpose |
|---------|---------|
| ![Pandas](https://img.shields.io/badge/-Pandas-150458?logo=pandas&logoColor=white) | Data manipulation and analysis |
| ![NumPy](https://img.shields.io/badge/-NumPy-013243?logo=numpy&logoColor=white) | Numerical computations |
| ![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557c?logo=python&logoColor=white) | Data visualization |
| ![Seaborn](https://img.shields.io/badge/-Seaborn-3776AB?logo=python&logoColor=white) | Statistical graphics |
| ![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?logo=jupyter&logoColor=white) | Interactive development environment |

---

## 📂 Project Structure

google-play-review-analysis/
│
├── 📓 analysis.ipynb              # Main Jupyter Notebook with analysis
├── 📊 GooglePlay_App_Data.csv     # Dataset file
├── 📄 README.md                   # Project documentation
├── 📜 LICENSE                     # MIT License
│
└── 📁 images/                     # Visualization outputs
├── rating_distribution.png
├── sentiment_analysis.png
├── time_trends.png
└── developer_response.png

---

## 🚀 Getting Started

### Prerequisites

bash
# Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

### Installation

bash
# Clone the repository
git clone https://github.com/farzadjenab/google-play-review-analysis.git

# Navigate to project directory
cd google-play-review-analysis

# Install required packages
pip install pandas numpy matplotlib seaborn jupyter

### Run the Analysis

bash
# Launch Jupyter Notebook
jupyter notebook analysis.ipynb

---

## 📊 Key Findings

### 1️⃣ Rating Distribution

| Rating | Count | Percentage |
|:------:|:-----:|:----------:|
| ⭐⭐⭐⭐⭐ (5) | ~180 | 65.2% |
| ⭐⭐⭐⭐ (4) | ~45 | 16.3% |
| ⭐⭐⭐ (3) | ~20 | 7.2% |
| ⭐⭐ (2) | ~10 | 3.6% |
| ⭐ (1) | ~21 | 7.6% |

---

### 2️⃣ Sentiment Analysis

| Sentiment | Percentage |
|-----------|:----------:|
| ✅ Positive (4-5 stars) | 81.5% |
| ⚪ Neutral (3 stars) | 7.2% |
| ❌ Negative (1-2 stars) | 11.2% |

---

### 3️⃣ Key Insights

#### 💡 Strengths Identified

- Simple and easy-to-use interface
- Strong security features
- Reliable password storage
- Fingerprint login feature
- Offline access capability

#### ⚠️ Areas for Improvement

- Backup and restore functionality
- Password recovery options
- Cross-device synchronization
- Import/export features

---

### 4️⃣ Developer Response Analysis

| Metric | Value |
|--------|:-----:|
| Response Rate | ~35% |
| Avg. Response Time | 2-5 days |
| Response to Low Ratings | Higher Priority ✓ |

---

## 📈 Visualizations

### Rating Distribution Chart


5 ⭐ ████████████████████████████████████  65%
4 ⭐ ██████████                            16%
3 ⭐ ████                                   7%
2 ⭐ ██                                     4%
1 ⭐ ████                                   8%

### Reviews Over Time

| Year | Review Volume |
|:----:|:-------------:|
| 2024 | ████████ |
| 2023 | ████████████████ |
| 2022 | ████████████████████ |
| 2021 | ████████ |
| 2020 | ████████████████ |
| 2019 | ████████ |

---

## 🔍 Analysis Steps

| Step | Description |
|:----:|-------------|
| 1 | **Data Loading** - Import dataset, check shape and types |
| 2 | **Data Cleaning** - Handle missing values, convert dates |
| 3 | **EDA** - Descriptive statistics, distribution analysis |
| 4 | **Visualization** - Create charts and graphs |
| 5 | **Insights** - Summarize findings and recommendations |

---

## 📝 Sample Code

python
# Load and preview data
import pandas as pd

df = pd.read_csv('GooglePlay_App_Data.csv')
print(f"Dataset Shape: {df.shape}")
print(f"Average Rating: {df['rating'].mean():.2f}")

# Sentiment categorization
def categorize_sentiment(rating):
if rating >= 4:
return 'Positive'
elif rating == 3:
return 'Neutral'
else:
return 'Negative'

df['sentiment'] = df['rating'].apply(categorize_sentiment)

---

## 🎓 Skills Demonstrated

| Category | Skills |
|----------|--------|
| **Data Wrangling** | Pandas DataFrame operations, filtering, grouping |
| **Data Cleaning** | Handling missing values, type conversion |
| **EDA** | Statistical analysis, distribution analysis |
| **Visualization** | Matplotlib, Seaborn charts |
| **Documentation** | Clear code comments, comprehensive README |

---

## 📌 Future Improvements

- [ ] 🔤 Add text analysis (WordCloud) for review content
- [ ] 🤖 Implement basic sentiment analysis using NLP
- [ ] 📊 Create interactive dashboards with Plotly
- [ ] 📈 Compare with competitor app reviews
- [ ] 🔄 Automate data collection with web scraping

---

## 👤 Author

**Farzad Jenab**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/farzadjenab)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/farzadjenab)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jenabfarzad@yahoo.com)

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- 📱 Google Play Store for the data source
- 🐍 Python community for amazing libraries
- 📚 Data Science community for learning resources

---

<div align="center">

**⭐ If you found this project helpful, please give it a star! ⭐**

---

*Made with ❤️ and Python*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Made with Love](https://img.shields.io/badge/Made%20with-❤️-red)

</div>



