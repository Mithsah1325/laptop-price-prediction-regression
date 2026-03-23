# Laptop Price Predictor 💻

A Machine Learning-based web application that predicts the price of a laptop based on its configuration (Brand, RAM, GPU, OS, etc.).

## 🚀 Features
- **Machine Learning Pipeline:** Implements a regression model to provide accurate price estimates.
- **Interactive Web App:** Built with **Flask** for a user-friendly interface.
- **Containerized:** Includes a **Dockerfile** for easy deployment and consistent environments.
- **Data Analysis:** Includes a detailed Jupyter Notebook covering data cleaning, EDA, and model training.

## 🛠️ Tech Stack
- **Language:** Python
- **ML Libraries:** Pandas, NumPy, Scikit-Learn
- **Web Framework:** Flask
- **Deployment:** Docker, Heroku (via Procfile)

## 📁 Project Structure
- `app.py`: The Flask application script.
- `laptop-price-predictor.ipynb`: Notebook for model development.
- `laptop_data.csv`: The raw dataset used for training.
- `pipe.pkl` & `df.pkl`: Exported model and dataframe for the web app.
- `Dockerfile`: Instructions for building the Docker image.
- `requirements.txt`: Python dependencies.

## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Mithsah1325/laptop-price-prediction-regression.git](https://github.com/Mithsah1325/laptop-price-prediction-regression.git)
   cd laptop-price-prediction-regression
