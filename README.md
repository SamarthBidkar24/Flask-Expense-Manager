# Premium Expense Tracker Dashboard

A lightweight, beautiful, and fully featured single-page Expense Tracker dashboard built with Python, Flask, SQLite, SQLAlchemy, and styled using Tailwind CSS and Chart.js.

This application features a modern dark mode dashboard, complete with dynamic transaction filtering, interactive charts (pie and bar charts), edit/delete capabilities, and filtered CSV exporting.

---

## ✨ Features

* **📊 Live Data Visualization (Chart.js):**
  * **By Category (Pie Chart):** Break down expenditures across categories (Food, Transport, Rent, Utilities, Health) with a vibrant, modern color scheme.
  * **Spending Over Time (Bar Chart):** Track your daily spend amounts over time dynamically.
* **🔍 Real-time Filtering:**
  * Filter transaction tables and chart data simultaneously by start date, end date, and category.
* **💾 Full CRUD Functionality:**
  * Add new expenses with inline form validation.
  * Edit existing expenses in a dedicated modal/form editor.
  * Safe deletion of expenses with action confirmation.
* **📥 CSV Export:**
  * Download the currently filtered list of expenses into a standard CSV file with dynamic, search-specific filenames.
* **🎨 Modern Premium Dark Theme:**
  * Fully styled with Tailwind CSS, utilizing a dark slate color scheme, curated HSL border highlights, and subtle interactive micro-animations.

---

## 📂 Project Structure

```text
Flask App/
│
├── app.py                  # Core Flask server, DB configuration, and route handlers
├── instance/
│   └── expense.db          # SQLite database (ignored in git)
├── templates/
│   ├── base.html           # Main base layout template
│   ├── index.html          # Tailwind CSS dashboard with inline Chart.js scripts
│   └── edit.html           # Edit form page for updating expenses
└── README.md               # Project documentation (this file)
```

---

## 🛠️ Tech Stack

* **Backend:** Flask (Python web framework)
* **Database & ORM:** SQLite with Flask-SQLAlchemy (Object-Relational Mapping)
* **Frontend:** HTML5 with Tailwind CSS (via CDN)
* **Data Visualization:** Chart.js (CDN integrations with dark-theme color matching)

---

## 🛣️ API & Route Handlers

* **`GET /` (index)**
  * Renders the main dashboard template. Applies query string filters (`start`, `end`, `category`) to transaction lists and chart data.
* **`POST /add`**
  * Adds and commits a new expense record with backend validation checks.
* **`GET /edit/<id>` & `POST /edit/<id>`**
  * Renders the editor page for a specific transaction and commits the edited values.
* **`POST /delete/<id>`**
  * Deletes a transaction from the SQLite database.
* **`GET /export.csv`**
  * Generates and triggers the download of a custom-filtered CSV containing date, description, category, and formatted decimal amount.

---

## 🚀 Getting Started

### Prerequisites
* Python 3.8+ installed
* `pip` package manager

### 1. Install Dependencies
Install the required packages:
```bash
pip install flask flask-sqlalchemy
```

### 2. Run the Application
Start the Flask development server:
```bash
python app.py
```

The application will run at `http://127.0.0.1:5000/`. The database file (`instance/expense.db`) will be automatically created on startup if it doesn't already exist.
