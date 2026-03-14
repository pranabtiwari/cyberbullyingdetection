# Cyberbullying Detection Using Python & Machine Learning

This project implements a machine learning system to detect cyberbullying in text messages. It uses natural language processing (NLP) techniques and a Linear SVC model to classify text as either cyberbullying or not.

## Project Overview

The core of the project is a Flask web application that allows users to input text and get a prediction. The model was trained on a labeled dataset using TF-IDF vectorization and several classifiers, with LinearSVC achieving the best performance.

Key features:
- **Web Interface:** Simple and easy-to-use interface for checking text.
- **Machine Learning:** Utilizes a pre-trained LinearSVC model for high accuracy.
- **Text Preprocessing:** Removes stopwords and applies TF-IDF transformation.

## Project Structure

- `app.py`: The main Flask application file.
- `Cyber Bulling Detection Using Python.ipynb`: Jupyter notebook used for data analysis and model training.
- `dataset.csv`: The dataset used for training the models.
- `requirements.txt`: List of Python dependencies.
- `templates/`: HTML templates for the web interface.
- `*.pkl`: Serialized machine learning models and vectorizers (e.g., `LinearSVCTuned.pkl`, `tfidfvectoizer.pkl`).

## Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd cyberbullying_detection
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Run the application:**
   ```bash
   python app.py
   ```

2. **Access the web interface:**
   Open your web browser and go to `http://127.0.0.1:5000/`.

3. **Test for Cyberbullying:**
   Enter a sentence or phrase into the text box and click "Predict". The application will display whether the text is classified as cyberbullying or not.

## Model Details

The application uses a **Linear Support Vector Classifier (LinearSVC)** which was tuned for optimal performance. The text is vectorized using **TF-IDF (Term Frequency-Inverse Document Frequency)**.

Other models trained and available in the repository include:
- Logistic Regression
- Multinomial Naive Bayes
- Decision Tree
- AdaBoost
- SGD Classifier
- Bagging Classifier

## Dependencies

- Python 3.x
- Flask
- scikit-learn
- pandas (implied for data handling in notebook)
- numpy (implied)

## License

[MIT License](LICENSE) (Assuming MIT, or specify otherwise)
