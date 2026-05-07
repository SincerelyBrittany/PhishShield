# 🛡️ PhishShield Backend

This is the backend for **PhishShield**, a cybersecurity awareness app that educates users on phishing attacks through real-world simulations and keyword analysis. The backend is built with **Flask** and uses **SQLite** for lightweight local data storage.

---

## 🚀 Getting Started

### 1. Clone the repository and navigate to the backend

```bash
git clone https://github.com/sincerelybrittany/phishshield.git
cd phishshield/Backend
```

### 2. Set up your Python environment

```bash
python3 -m venv venv
source venv/bin/activate    # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Seed the database (quiz questions)

```bash
python seed_questions.py
```

### 5. Run the phishing keyword analysis

```bash
python phishing_analysis.py
```

This script:
- Loads phishing email text from `Phishing_Email.csv`
- Extracts and ranks keywords
- Saves the top keywords to the `phishing_patterns` table in `quiz_results.db`

You can customize the dataset path or minimum keyword frequency inside the script.

### 6. Start the Flask server

```bash
python app.py
```

The app will run at **http://127.0.0.1:5000**.

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/questions` | Returns all quiz questions |
| POST | `/submit` | Accepts quiz results (email, score, missed red flags) |
| GET | `/top-keywords` | Returns phishing keywords and their frequency |
| GET | `/top-keywords/common` | Returns only common phishing keywords |
| GET | `/top-keywords/uncommon` | Returns uncommon keywords |

---

## 📋 Full Example Workflow

```bash
source venv/bin/activate
pip install -r requirements.txt
python seed_questions.py
python phishing_analysis.py
python app.py
```

---

## 📝 Notes

- `quiz_results.db` is a lightweight local SQLite file. To reset it, delete the file and re-run the seeding scripts.
- Make sure `Phishing_Email.csv` has a column named `Email Text` or `body` for the analysis script to work.
- Adjust `phishing_analysis.py` if you switch to a different dataset or schema.
