# 💰 Smart Expense Tracker with Insights

A simple and beginner-friendly Python application to track daily expenses, analyze spending patterns, and generate useful insights.

---

## 📌 Problem Statement

Many individuals struggle to keep track of their daily expenses and understand where their money is going. This project helps users:

* Record daily expenses
* Categorize spending
* Analyze monthly expenses
* Get insights to reduce unnecessary spending

---

## 🚀 Features

* ➕ Add daily expenses (date, category, amount, description)
* 📊 Monthly expense summary
* 🥧 Category-wise expense visualization (Pie Chart)
* 🔍 Identify highest spending category
* 💡 Simple spending insights and suggestions
* 👤 Multi-user support (New User / Existing User)
* 💾 Data stored using JSON files

---

## 🛠️ Technologies Used

* Python
* JSON (for data storage)
* Matplotlib (for visualization)

---

## 📂 Project Structure

```
expense-tracker/
│
├── main.py
├── expenses.json
├── username.json   (for multiple users)
└── README.md
```

---

## ⚙️ How to Run

### 1️⃣ Install Python

Make sure Python is installed:

```
python --version
```

---

### 2️⃣ Install Required Library

```
pip install matplotlib
```

---

### 3️⃣ Run the Program

```
python main.py
```

---

## 👤 User Options

When you start the program:

* **New User** → Creates a new file (e.g., `uday.json`)
* **Existing User** → Loads your previous data

---

## 📊 Example Features

### ➤ Add Expense

```
Enter date: 2026-04-10  
Category: Food  
Amount: 250  
Description: Lunch  
```

---

### ➤ Monthly Summary

```
Summary for 2026-04  
Total Spending: ₹2500  
Food: ₹800  
Travel: ₹500  
```

---

### ➤ Insights

```
Highest spending category: Food  
Suggestion: Try reducing food expenses  
```

---

## 📈 Future Enhancements

* 🔐 User login with password
* 💸 Budget tracking feature
* 📤 Export to CSV/Excel
* 🌐 Web app version (Streamlit/Django)
* 📱 Mobile app integration

---

## 🎯 Learning Outcomes

* File handling in Python
* Working with JSON data
* Data visualization using matplotlib
* Writing clean and modular code
* Building CLI-based applications

---

## 🤝 Contributing

Feel free to fork this project and improve it!

---

## 📜 License

This project is open-source and free to use.

---

## 🙌 Acknowledgment

Built as a beginner-friendly project to practice Python and problem-solving skills.
