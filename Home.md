
## The Problem: Expense Tracker (Console Version)

Build a simple **Expense Tracker** that allows a user to:

1. **Add an expense** (description, amount, category)
2. **View all expenses**
3. **View total spent**
4. **Exit**

### Requirements (both Android and Java versions)

- Store expenses **in memory** (no database/files needed – keep it simple)
- Each expense has:
  - Description (String)
  - Amount (double/float, positive)
  - Category (String: e.g., "Food", "Transport", "Entertainment")
- Input validation: amount must be > 0
- Console-based menu (1-4)

---

## Option A: Java (Console Application)

### What to submit:
1. A single `ExpenseTracker.java` file that compiles and runs via terminal.
2. A short `README.txt` explaining:
   - How to compile and run
   - Which JDK version used
   - Any assumptions made

### Sample run:
```
--- Expense Tracker ---
1. Add Expense
2. View All Expenses
3. View Total Spent
4. Exit
Choice: 1
Description: Coffee
Amount: 4.50
Category: Food
Expense added!

1. Add Expense
2. View All Expenses
...
```

**Bonus (optional, not graded strictly):**  
Sort expenses by amount or filter by category.

---

## Option B: Android (Basic UI)

### What to submit:
1. Android Studio project folder (zipped) or link to a GitHub repo.
2. The app must work on API 24+ (Android 7.0).
3. **UI elements:**
   - EditText for description
   - EditText for amount
   - EditText for category (or Spinner with predefined categories)
   - Button: "Add Expense"
   - ListView or RecyclerView showing all expenses
   - TextView showing total spent (updates after each add)
4. No need for persistence – clear on app restart is fine.

### Layout sketch:
```
[Description: ___________]
[Amount:      ___________]
[Category:    ___________]
[   ADD EXPENSE   ]

Expenses:
- Coffee, $4.50 (Food)
- Bus, $2.75 (Transport)

Total spent: $7.25
```

---

## Grading Rubric (for you to assess)

| Criteria | Points | Java | Android |
|----------|--------|------|---------|
| **Environment setup** (compiles/runs without errors) | 20 | ✓ | ✓ |
| **Code compiles & runs** on your machine | 20 | ✓ | ✓ |
| **Menu/UI works correctly** | 20 | ✓ | ✓ |
| **Add expense validation** (amount >0) | 10 | ✓ | ✓ |
| **Display all expenses** | 10 | ✓ | ✓ |
| **Total spent calculation** | 10 | ✓ | ✓ |
| **Code readability** (naming, formatting, structure) | 10 | ✓ | ✓ |

**Total: 100 points**

---

## Submission Instructions for Your Colleague

> Choose **either Java or Android**. Complete the Expense Tracker app as described.  
> Submit:  
> - **Java**: one `.java` file + `README.txt`  
> - **Android**: zip of project folder (or GitHub link) + screenshot of running app  

> You have **2 hours**. Focus on getting a working solution first, then improve.

---
