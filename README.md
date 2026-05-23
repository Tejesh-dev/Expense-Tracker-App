# Expense-Tracker-App
A simple Expense Tracker web application built using HTML, CSS, and JavaScript.

This project helps users:

Add expenses
Delete expenses
Filter expenses by category
Calculate total expense
Save data using Local Storage
🚀 Features

✅ Add new expenses
✅ Delete expenses
✅ Filter by category
✅ Dynamic total calculation
✅ Data stored in browser using Local Storage
✅ Responsive and clean UI

🛠️ Technologies Used
HTML5
CSS3
JavaScript (Vanilla JS)
📂 Project Structure
expense-tracker/
│
├── index.html
├── style.css
├── script.js
└── README.md
📌 Concepts Covered
HTML
Forms
Inputs
Select dropdown
Buttons
Lists
Semantic structure
CSS
Flexbox
Spacing
Layout styling
Responsive container
Button styling
JavaScript
Variables
Arrays
Objects
Functions
DOM Manipulation
Event Listeners
Form Handling
Validation
Array Methods
forEach()
filter()
reduce()
Local Storage
JSON Methods
Dynamic Rendering
⚙️ How It Works
1. User Adds Expense

User fills:

Title
Amount
Category

Then clicks:

Add Expense
2. Expense Object Created

Example:

{
  id: 171234567,
  title: "Pizza",
  amount: 300,
  category: "Food"
}
3. Expense Stored in Array
expenses.push(expense)
4. Data Saved to Local Storage
localStorage.setItem()

This keeps data saved even after page refresh.

5. UI Dynamically Updated

JavaScript:

Creates list items
Shows expenses
Calculates total
Updates screen automatically
🧠 Important JavaScript Logic
filter()

Used for:

Deleting expenses
Category filtering

Example:

expenses.filter(expense => expense.category === "Food")
reduce()

Used for total calculation.

Example:

const total = expenses.reduce((sum, expense) => {
  return sum + expense.amount;
}, 0);
JSON.stringify()

Converts array/object → string.

Needed because:

localStorage only stores strings
JSON.parse()

Converts string → array/object.

Used while loading saved data.

📷 Future Improvements
Edit expense feature
Dark mode
Search expense
Monthly analytics
Charts and graphs
Backend integration
User authentication
🎯 Learning Outcome

After completing this project, you will understand:

How JavaScript interacts with HTML
How dynamic UI rendering works
How browser storage works
Real-world CRUD operations
Basic frontend application architecture
📚 Beginner Friendly Project

This project is great for:

JavaScript beginners
Frontend practice
DOM practice
Mini portfolio projects
👨‍💻 Author

Developed by Tejesh 🚀
