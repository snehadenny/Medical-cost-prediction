![Python](https://img.shields.io/badge/Python-3.10-blue)
![Flask](https://img.shields.io/badge/Framework-Flask-black)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

# 🏥 Medical Insurance Cost Prediction System

An AI-powered medical insurance cost prediction web application built using Flask and Machine Learning.  
The system predicts estimated insurance charges for individuals based on personal and health-related information such as age, BMI, smoking habits, region, and number of dependents.

The project uses a Linear Regression model trained on real-world insurance datasets to provide fast and accurate insurance cost estimation through a lightweight web interface.

---

# 🚀 Key Features

- 🧠 Machine Learning-based insurance prediction
- ⚡ Real-time cost estimation
- 🌐 Flask-powered web application
- 📊 Linear Regression prediction model
- 🩺 Health & lifestyle factor analysis
- 📈 Trained using real-world insurance dataset
- 💻 Simple and responsive frontend
- 🔄 Dynamic prediction generation

---

# 📸 Application Preview

<p align="center">
  <img src="./assets/demo.png" width="85%"/>
</p>

---

# 🧠 Project Overview

The Medical Insurance Cost Prediction System helps estimate medical insurance charges based on user-provided details.

The application collects information such as:
- Age
- BMI
- Smoking status
- Gender
- Region
- Number of children

The trained Machine Learning model analyzes these factors and predicts an estimated insurance cost instantly through the Flask web application.

---

# ⚙️ How It Works

1. User enters personal and health-related details
2. Flask backend receives user input
3. Input data is preprocessed
4. Trained Linear Regression model performs prediction
5. Estimated insurance cost is generated
6. Result is displayed instantly on the web interface

---

# 🛠 Technology Stack

## Programming Language
- Python 3.10

## Machine Learning
- Scikit-learn
- Linear Regression

## Backend
- Flask

## Frontend
- HTML
- CSS
- Jinja2 Templates

## Data Processing
- Pandas
- NumPy

---

# 📊 Machine Learning Model

The project uses a **Linear Regression** model trained using the Medical Cost Personal Dataset.

## Input Features
- Age
- Gender
- BMI
- Number of Children
- Smoking Status
- Region

## Output
- Predicted Medical Insurance Cost

---

# 🧪 Dataset Information

## Dataset Name
Medical Cost Personal Dataset

## Source
Kaggle Insurance Dataset

## Dataset Attributes

| Feature | Description |
|----------|-------------|
| age | Age of beneficiary |
| sex | Gender |
| bmi | Body Mass Index |
| children | Number of dependents |
| smoker | Smoking status |
| region | Residential area |
| charges | Medical insurance charges |

---

# 📂 Project Structure

```bash
Medical-Insurance-Cost-Prediction/
│
├── app.py                     # Flask Application
├── train.py                   # ML Model Training Script
├── insurance.csv              # Dataset
├── insurance_model.pkl        # Saved Trained Model
├── templates/
│   └── index.html             # Frontend Interface
├── assets/
│   └── demo.png               # Application Screenshot
└── README.md
```

---

# 🛠 Installation & Setup

## Step 1 — Clone Repository

```bash
git clone https://github.com/snehadenny/Medical-Insurance-Cost-Prediction.git

cd Medical-Insurance-Cost-Prediction
```

---

## Step 2 — Create Virtual Environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

---

## Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Step 4 — Train the Model

```bash
python train.py
```

---

## Step 5 — Run Flask Application

```bash
python app.py
```

---

## Step 6 — Open Application

Visit:

```bash
http://127.0.0.1:5000
```

---

# 📈 Prediction Workflow

```text
User Input
    ↓
Flask Backend
    ↓
Data Preprocessing
    ↓
Linear Regression Model
    ↓
Insurance Cost Prediction
    ↓
Result Display
```

---

# 🚀 Future Improvements

- Advanced ML algorithms
- Improved UI/UX
- Cloud deployment
- User authentication system
- Insurance report generation
- Model accuracy optimization
- API integration support

---

# 👨‍💻 Contributor

- Sneha Denny

---

# 📜 License

This project is licensed under the MIT License.
