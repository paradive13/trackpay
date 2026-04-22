# 🚀 TrackPay — Smart Expense Tracker (UPI Style)

TrackPay is a modern fintech-style expense tracking app inspired by Google Pay / PhonePe.

It helps users:

* Manage budgets by category
* Track transactions
* Analyze spending with insights
* Visualize data with charts

---

## 🧠 Features

* 💳 UPI-style payment UI
* 📊 Insights dashboard (charts + analytics)
* 🗂 Category-based budgeting
* 🏦 Bank management
* ➕ Add money (credit/debit system)
* ⚡ FastAPI backend
* 🎨 Flutter frontend (modern UI)

---

## 🛠 Tech Stack

**Frontend:**

* Flutter

**Backend:**

* FastAPI
* SQLAlchemy
* SQLite

---

## ⚙️ Setup Instructions

### 🔹 1. Clone Repository

```bash
git clone https://github.com/paradive13/trackpay.git
cd trackpay
```

---

### 🔹 2. Backend Setup

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

Backend will run on:

```
http://127.0.0.1:8000
```

---

### 🔹 3. Frontend Setup

```bash
cd frontend/trackpay_app
flutter pub get
flutter run
```

---

## 📱 API Base URL

Make sure to update in Flutter:

```
lib/services/api.dart
```

```dart
static const baseUrl = "http://YOUR_IP:8000";
```

---

## 🤝 Contribution

Feel free to fork and improve the project!

---

## 👨‍💻 Author

Khan Jannat Zubair
