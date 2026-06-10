# Expense Tracker Web Application

A lightweight, beautiful single-page Expense Tracker dashboard built with Python, Flask, SQLite, SQLAlchemy, and styled using Tailwind CSS. It allows users to log expenses, view total expenditures, and visualize their spending.

---

## 📂 Project Structure

```text
Flask App/
│
├── app.py                  # Core Flask server, DB configuration, and route handlers
├── instance/
│   └── expense.db          # Auto-generated SQLite database file (ignored in git)
├── templates/
│   └── index.html          # Tailwind CSS dashboard and Jinja2 frontend template
└── README.md               # Codebase overview and documentation (this file)
```

---

## 🛠️ Tech Stack
* **Backend:** Flask (Python web framework)
* **Database & ORM:** SQLite with Flask-SQLAlchemy (Object-Relational Mapping)
* **Frontend:** HTML5 with Tailwind CSS (via CDN)
* **Data Visualization:** Chart.js (CDN scripts included, canvas containers ready)

---

## 🔍 Codebase Examination

### 1. Backend: `app.py`
The Flask application configures a connection to a local SQLite database named `expense.db` stored in the `instance/` folder.

#### 🗄️ Database Model: `Expense`
Defined using SQLAlchemy, representing the database schema:

| Column Name   | Data Type       | Properties                   | Description                             |
| :------------ | :-------------- | :--------------------------- | :-------------------------------------- |
| `id`          | `Integer`       | Primary Key, Auto-increment  | Unique identifier for each expense      |
| `description` | `String(120)`   | Non-nullable                 | Description of the expenditure          |
| `amount`      | `Float`         | Non-nullable                 | Monetary value of the expense           |
| `category`    | `String(120)`   | Non-nullable                 | E.g., Food, Transport, Rent, etc.       |
| `date`        | `Date`          | Non-nullable, Default: Today | Date of the transaction                 |

#### 🛣️ Route Handlers
The application exposes three routes:

* **`GET /` (index)**
  * Queries all `Expense` entries from the database, sorted by date in descending order (newest first).
  * Calculates the sum of all expenses.
  * Renders `templates/index.html` passing the lists of expenses, configured categories, and calculated total.

* **`POST /add` (add)**
  * Extracts form parameters (`description`, `amount`, `category`, `date`) from request payload.
  * Validates inputs: ensuring required fields are populated, and the amount is a positive number.
  * Parses incoming date strings into `datetime.date` objects, falling back to the current date if empty.
  * Adds and commits the new `Expense` record to SQLite.
  * Uses Flask flash messages to display status notifications (`success` / `error`).

* **`POST /delete/<int:expense_id>` (delete)**
  * Fetches the expense by its ID or returns a `404 Not Found` error.
  * Deletes the record from the database and commits the change.
  * Displays a success flash message and redirects to the dashboard.

---

### 2. Frontend: `templates/index.html`
A responsive single-page template using Tailwind CSS utility classes and Jinja2 syntax to dynamically display database records.

* **Add Expense Form:** Maps directly to `POST /add` using appropriate input names (`description`, `amount`, `date`, `category`).
* **Dynamic Table:** Uses Jinja2 (`{% for e in expenses %}`) to iterate through SQLite records, formatting currencies (e.g., `₹{{ '%.2f'|format(e.amount) }}`) and formatting dates.
* **Flash Message Containers:** Prepared to display feedback alerts upon successful adding or deletion.

---

## 🚀 Getting Started

### Prerequisites
* Python 3.8+ installed
* `pip` package manager

### 1. Install Dependencies
Install the required Python packages:
```bash
pip install flask flask-sqlalchemy
```

### 2. Run the Application
Start the Flask development server:
```bash
python app.py
```
The application will boot up at `http://127.0.0.1:5000/`. The database file (`instance/expense.db`) will be automatically created on startup if it doesn't already exist.

---

## 💡 Notes and Recommended Next Steps

While examining the codebase, a few items were identified as incomplete or targets for enhancement:

1. **Delete Button Action:**
   The Delete button in the table rows (`templates/index.html`) is currently a static `<button>`. To trigger the `/delete/<id>` route, it should be wrapped in a small POST form or tied to a JavaScript click event that calls the endpoint.
   * *Example fix for the table cell:*
     ```html
     <form action="{{ url_for('delete', expense_id=e.id) }}" method="post" class="inline">
       <button type="submit" class="text-rose-300 hover:text-rose-200 text-xs border border-rose-400/30 px-3 py-1 rounded-lg">
         Delete
       </button>
     </form>
     ```

2. **Chart Rendering Logic:**
   The HTML template loads `Chart.js` and provides canvas elements (`catChart` and `dayChart`), but there is no JavaScript block rendering the actual chart data. You will need to serialize the expense categories and amounts and initialize the charts in a script tag.

3. **Backend Filtering:**
   The filters section (Start Date, End Date, Category) is visually styled on the page but has not been connected to the backend yet. The `/` route currently fetches all expenses without applying query parameter filters.
