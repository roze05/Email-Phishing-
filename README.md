# Email-Phishing-
# Phishing Email Detector

A basic machine learning project using `scikit-learn` to classify emails as "Phishing" or "Safe" based on their textual content and URLs.

## Features
- Trains on a sample dataset (`dataset.csv`).
- Extracts textual and URL-based features using `TfidfVectorizer`.
- Classifies emails using a Multinomial Naive Bayes model.
- Automatically calculates and prints Accuracy and a Confusion Matrix.
- Includes a test suite for custom unseen emails.

## Project Structure
- `dataset.csv`: Contains synthetic sample emails labeled `1` (Phishing) and `0` (Safe).
- `train_model.py`: The main Python script that handles data loading, training, evaluation, and testing.
- `requirements.txt`: Python package dependencies.
- `.gitignore`: Standard ignore file for Python projects.

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd phishing_detector
