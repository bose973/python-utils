📊 Personal Expense Tracker
📝 Problem Statement
In today’s fast-paced world, individuals need to track and manage their expenses effectively.
This project is a Personal Expense Tracker that allows users to:
Log daily expenses
Categorize them
Track spending against a monthly budget
Save and load expenses from a file for future reference

🎯 Objectives
Design and implement a personal expense tracker that enables users to manage their expenses.
Allow users to categorize expenses and set monthly budgets.
Implement file-handling functionality to save and load expense data.
Create an interactive, menu-driven interface for ease of use.

⚙️ Features & Steps to Perform
1. Add an Expense
Prompt the user for expense details:
Date (YYYY-MM-DD)
Category (e.g., Food, Travel)
Amount spent
Brief description
Store each expense in a list as a dictionary:

python
{'date': '2024-09-18', 'category': 'Food', 'amount': 15.50, 'description': 'Lunch with friends'}
2. View Expenses
Retrieve and display all stored expenses.

Loop through the list and show:
Date
Category
Amount
Description

Validate data before displaying:
Skip incomplete entries or notify the user.

3. Set and Track Budget
Input a monthly budget.
Calculate total expenses recorded so far.
Compare with the monthly budget:
If exceeded → show warning:
You have exceeded your budget!

If within budget → show remaining balance:
You have 150 left for the month

4. Save and Load Expenses
Save: Write all expenses to a CSV file (date, category, amount, description).
Load: Read saved data from the CSV file when the program starts.
Load expenses back into the list so users can continue seamlessly.

5. Interactive Menu
Display options:
Add expense
View expenses
Track budget
Save expenses
Exit

Allow user to select by number.
Implement conditions:
1 → Add expense
2 → View expenses
3 → Track budget
4 → Save expenses
5 → Save & Exit

📂 File Handling
Expenses are saved in CSV format for portability and easy editing.

🚀 How to Run
Clone the repository.
Run the jupyter notebook:
Project.ipynb
Use the interactive menu to manage your expenses.