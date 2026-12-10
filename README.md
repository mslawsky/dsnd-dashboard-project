
# Employee Performance & Recruitment Risk Dashboard

**A FastHTML dashboard and installable Python package that help managers at a manufacturing company track employee and team performance and spot who is at risk of being recruited by a competitor.**

![Python](https://img.shields.io/badge/Python-3.11-blue) ![FastHTML](https://img.shields.io/badge/FastHTML-HTMX-informational) ![SQLite](https://img.shields.io/badge/SQLite-database-lightgrey) ![pytest](https://img.shields.io/badge/tests-pytest-green)

---

## Table of Contents
- [Business Scenario](#business-scenario)
- [Solution Overview](#solution-overview)
- [The Dashboard](#the-dashboard)
- [Data Model](#data-model)
- [Technical Architecture](#technical-architecture)
- [Repository Structure](#repository-structure)
- [Installation & Usage](#installation--usage)
- [Testing & Continuous Integration](#testing--continuous-integration)
- [Skills Demonstrated](#skills-demonstrated)
- [Future Enhancements](#future-enhancements)
- [Contact Information](#contact-information)

---

## Business Scenario
Upper management at a manufacturing company is worried about losing its best employees to competitors. The data team has already put three pieces in place:

- **Manager data-entry form:** Managers record each employee's positive and negative performance events.
- **`employee_events` database:** A SQLite database stores everything entered through the form.
- **Recruitment risk model:** A teammate trained a machine learning model on this data that predicts how likely an employee is to be recruited by another company.

**My assignment:** build a dashboard that lets managers monitor performance and predicted recruitment risk for a single employee or a whole team.

The company also has a technical standard: every data team must publish a tested Python API for the databases it owns, so other teams can pull business-critical datasets without writing SQL. Dashboards must be built on the team's existing FastHTML codebase.

## Solution Overview
| Business requirement | How it is met |
|---|---|
| Show the productivity of one employee or a team | Cumulative positive and negative event chart, switchable between Employee and Team views |
| Show an employee's recruitment risk, or a team's average risk | Horizontal bar chart scored live by the pre-trained model (team view averages each member's probability) |
| Give other data teams access without writing SQL | The `employee_events` Python package, installable with pip |
| Keep business-critical data tested | pytest suite run automatically by GitHub Actions on every push to `main` |

## The Dashboard

![Employee Performance Dashboard](dashboard.png)

The screenshot shows the Employee view for **Alex Martinez**, and it illustrates how the three panels work together:

- **Cumulative Events (line chart):** From October 2023 through October 2024, Alex built up about 680 positive events against roughly 410 negative ones. The positive line climbs faster and the gap widens over time, which points to steadily improving performance.
- **Predicted Recruitment Risk (bar chart):** The model puts Alex's probability of being recruited away at well under 0.1 on a 0–1 scale, which is low risk.
- **Manager Notes (table):** The notes explain the numbers. They include initiative (fixing a machine before it caused downtime), teamwork (mediating a conflict, staying late for an unexpected shipment), and a couple of lapses (minor quality issues, a missed meeting).

Put together, this is a reliable contributor with a low current flight risk. A manager might use this view to recognize Alex's initiative before that risk changes.

**How to use it:**
1. Pick **Employee** or **Team** with the radio buttons. HTMX reloads the dropdown with the right list without refreshing the page.
2. Choose a name from the dropdown and click **Submit**.
3. The page redirects to `/employee/{id}` or `/team/{id}` and draws both charts and the notes table for that selection.

## Data Model
`employee_events.db` contains four related tables:

| Table | Key columns | Description |
|---|---|---|
| `employee` | `employee_id` (PK), `first_name`, `last_name`, `team_id` | One row per employee |
| `team` | `team_id` (PK), `team_name`, `shift`, `manager_name` | One row per team |
| `employee_events` | `event_date`, `employee_id` (FK), `team_id` (FK), `positive_events`, `negative_events` | Daily performance event counts from the manager form |
| `notes` | `employee_id`, `team_id`, `note_date`, `note` | Qualitative manager notes |

## Technical Architecture

### 1. `employee_events` Python package (`python-package/`)
- **SQL execution layer (`sql_execution.py`):** A `QueryMixin` class opens a connection to the database, runs the query, closes the connection, and returns the result as a pandas DataFrame (`pandas_query`) or a list of tuples (`query`). Matching `@query` and `@pandas_query` decorators let a method simply return a SQL string and have it run automatically.
- **Inheritance to avoid repeated code (`query_base.py`):** `QueryBase` holds the queries that work for both employees and teams, such as `event_counts` and `notes`. It builds table and join-column names from a `name` class attribute (`employee` → `employee_id`, `team` → `team_id`), so one query serves both.
- **Subclasses (`employee.py`, `team.py`):** `Employee` and `Team` set `name` and add only what is specific to each: `names`, `username`, and `model_data`, the feature query that feeds the ML model.
- **Packaging (`setup.py`):** Builds a distributable `.tar.gz` in `python-package/dist/` and installs the package so `dashboard.py` imports it like any other library.

### 2. FastHTML dashboard (`report/`)
The dashboard extends the team's pre-built component library using polymorphism. Every component method takes the same two arguments, `entity_id` and `model` (an `Employee` or `Team` instance), so one set of components serves both views.

| Dashboard class | Parent class | Role |
|---|---|---|
| `Header` | `BaseComponent` | Page title from the model's `name` |
| `ReportDropdown` | `Dropdown` | Fills the selector from `model.names()` |
| `LineChart` | `MatplotlibViz` | Cumulative positive and negative events over time |
| `BarChart` | `MatplotlibViz` | Loads `model.pkl` and plots predicted recruitment risk |
| `NotesTable` | `DataTable` | Manager notes from `model.notes()` |
| `Visualizations` | `CombinedComponent` | Places the two charts side by side |
| `DashboardFilters` | `FormGroup` | Radio buttons and dropdown, wired to HTMX |
| `Report` | `CombinedComponent` | Assembles the full page |

**Routes:** `/` (default view, Employee 1), `/employee/{id}`, `/team/{id}`, plus `/update_dropdown` (HTMX dropdown refresh) and `/update_data` (form submission redirect).

### 3. Machine learning integration
`report/utils.py` uses pathlib to find and unpickle `assets/model.pkl`. `BarChart` passes each entity's summed positive and negative events to the model's `predict_proba`. Employees show their own probability, and teams show the mean across their members.

## Repository Structure
```
├── README.md
├── dashboard.png                        # Dashboard screenshot
├── requirements.txt                     # Project dependencies
├── start                                # Launches the dashboard
├── .github
│   └── workflows
│       └── tests.yml                    # GitHub Action: runs pytest on push to main
├── assets
│   ├── model.pkl                        # Pre-trained recruitment risk model
│   └── report.css                       # Dashboard styling
├── python-package
│   ├── employee_events
│   │   ├── __init__.py
│   │   ├── employee.py                  # Employee subclass and queries
│   │   ├── employee_events.db           # SQLite database
│   │   ├── query_base.py                # Shared QueryBase parent class
│   │   ├── sql_execution.py             # QueryMixin and query decorators
│   │   └── team.py                      # Team subclass and queries
│   ├── requirements.txt
│   └── setup.py
├── report
│   ├── base_components                  # Reusable UI building blocks
│   │   ├── __init__.py
│   │   ├── base_component.py
│   │   ├── data_table.py
│   │   ├── dropdown.py
│   │   ├── matplotlib_viz.py
│   │   └── radio.py
│   ├── combined_components              # Multi-component layouts
│   │   ├── __init__.py
│   │   ├── combined_component.py
│   │   └── form_group.py
│   ├── dashboard.py                     # Dashboard subclasses and FastHTML routes
│   └── utils.py                         # Project paths and model loader
└── tests
    └── test_employee_events.py          # pytest fixtures and tests
```

## Installation & Usage
**1. Clone the repository**
```bash
git clone https://github.com/mslawsky/dsnd-dashboard-project.git
cd dsnd-dashboard-project
```

**2. Create and activate a virtual environment**
```bash
python -m venv env
source env/bin/activate        # Windows: env\Scripts\activate
```

**3. Install dependencies and the `employee_events` package**
```bash
pip install -r requirements.txt
pip install -e python-package/
```

**4. (Optional) Build the package distribution**
```bash
cd python-package
python setup.py sdist          # creates dist/employee_events-<version>.tar.gz
cd ..
```

**5. Launch the dashboard**
```bash
bash start
# or: python report/dashboard.py
```
Open the local address shown in the terminal, then try `/`, `/employee/2`, and `/team/2`.

## Testing & Continuous Integration
`tests/test_employee_events.py` uses pytest fixtures (`db_path`, `db_conn`, `table_names`) to check the database before any business logic depends on it:

| Test | What it confirms |
|---|---|
| `test_db_exists` | `employee_events.db` is at the expected path |
| `test_employee_table_exists` | The `employee` table is present |
| `test_team_table_exists` | The `team` table is present |
| `test_employee_events_table_exists` | The `employee_events` table is present |

Run locally:
```bash
pytest
```

A GitHub Actions workflow (`.github/workflows/tests.yml`) installs the package and runs the full suite on every push and pull request to `main`, so a broken data source is caught before it reaches managers.

## Skills Demonstrated
- **Object-Oriented Programming:** Inheritance, mixins, method overriding, and polymorphism across a shared component interface
- **Python Packaging:** Building and installing a reusable package with `setup.py`
- **SQL:** Joins, aggregation, and dynamic queries that serve several entity types
- **Python Decorators:** Wrapping functions that return SQL strings so they run against the database
- **Web Development:** FastHTML routing with HTMX for dynamic page updates
- **Machine Learning Deployment:** Serving a pickled model's predictions inside a live application
- **Data Visualization:** Matplotlib charts rendered into HTML
- **Testing & CI/CD:** pytest fixtures and automated GitHub Actions workflows
- **People Analytics:** Turning performance data into retention insight managers can act on

## Future Enhancements
- **Risk color scale:** Color the recruitment-risk bar by threshold (for example green, amber, red) so high-risk employees stand out at a glance.
- **Dynamic title:** Show "Employee Performance" or "Team Performance" depending on the filter selection.
- **Team drill-down:** Rank team members by risk so managers can see who is driving a team's average.
- **Event-rate trends:** Add a rolling positive-to-negative ratio to catch slowing momentum earlier than cumulative counts can.

---

## Contact Information
- **LinkedIn:** [linkedin.com/in/melissaslawsky](https://www.linkedin.com/in/melissaslawsky)
- **Client Results:** [melissaslawsky.com/portfolio](https://melissaslawsky.com/portfolio)
- **Tableau Public:** [Tableau Public portfolio](<your-tableau-public-url>)
- **Email:** [melissa@melissaslawsky.com](mailto:melissa@melissaslawsky.com)

---

*This project was completed as part of the Udacity Data Science Nanodegree program. Starter code, the database, and the pre-trained model were provided by Udacity.*

© 2026 Melissa Slawsky. All rights reserved.
