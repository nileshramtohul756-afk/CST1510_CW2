<div align="center">

# Pouroushottam Ramtohul's Data App

**A Streamlit app for viewing and working with country-level COVID-19 data.**

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/built%20with-Streamlit-ff4b4b.svg)](https://streamlit.io/)

</div>

---

## About

Create an account to browse the COVID-19 records, use the dashboard to explore the dataset, make changes to stored rows, or ask the AI assistant questions about the data.

## Features

- **Accounts:** sign up and log in; passwords are saved as bcrypt hashes with individual salts.
- **Data browser:** search within a selected column, narrow results using the deaths slider, sort the rows, and inspect the results.
- **Dashboard:** choose a text category and a numeric measure, filter the values to display, and view summary metrics and charts.
- **Record management:** insert a row, change a value in an existing row, or remove a row.
- **Ask AI:** ask questions using Groq by default. The app provides summary statistics, a small sample, and rows that match values mentioned in the question.

## Data

Country-level COVID-19 records come from the [disease.sh COVID-19 API](https://disease.sh/), through its `/v3/covid-19/countries` endpoint. `fetch_data.py` retains the country, continent, cases, deaths, recovered, and population fields, then writes them to `DATA/raw.csv`.

The downloaded file is a snapshot without dates, so the dashboard shows the available values rather than changes over time. Treat the figures as those recorded in the fetched dataset, not as guaranteed up-to-date totals.

## Technology

| Area | Tools |
|---|---|
| Language and app | Python, Streamlit |
| Data handling | pandas, requests |
| Database | SQLite |
| Password security | bcrypt |
| AI integration | OpenAI Python client with Groq's compatible API |
| Tests | pytest |

## Getting Started

### Requirements

- Python 3.11 or later
- Internet access to fetch the dataset and use the AI feature
- A Groq API key to use Ask AI (the rest of the app works without it)

### Install and run

Open PowerShell in the project folder, then create and activate a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
streamlit run main.py
```

### Configure Ask AI

Groq is the default provider for the AI page. Create an API key and add it to `.streamlit/secrets.toml`:

```toml
AI_API_KEY = "your-groq-api-key"
```

You can also set `AI_API_KEY` as an environment variable before launching Streamlit; it takes priority over the secrets file. Keep the key private. `.streamlit/secrets.toml` is ignored by Git. When you use Ask AI, the app sends your question, summary information, and any rows it matches to the selected provider.

Provider settings and model names are in `app_model/ai.py`. The configured Groq model is `openai/gpt-oss-120b`; changing the provider or model requires credentials and a model name supported by that service.

## Using the App

1. Register an account from the home page and log in.
2. Select **Data**, **Dashboard**, **Manage**, or **Ask AI** from the navigation menu.
3. On **Data**, search a field, adjust the deaths range, and choose a sort order.
4. On **Dashboard**, pick a category and measure, then select which category values to include.
5. On **Manage**, add a record, update one of its values, or delete it.
6. On **Ask AI**, ask about the available records. Clear the chat when you want to begin again.

## How It Works

1. `main.py` prepares the Streamlit session, creates the users table if needed, and displays the registration and sign-in forms.
2. `app_model/users.py` checks credentials and stores salted bcrypt password hashes in SQLite. `app_model/session.py` maintains the login state and restricts access to the data pages.
3. `fetch_data.py` retrieves and cleans country records from disease.sh. `load_data.py` imports the CSV into the SQLite records table.
4. The page scripts use shared functions in `app_model/records.py` and `app_model/db.py` to read and update database content.
5. Ask AI sends dataset statistics, a small sample, and rows matched from values in the question. Verify generated answers against the records.

## Project Structure

```text
CST1510_CW2/
├── main.py                 # Streamlit entry point: registration and login
├── fetch_data.py           # Fetch and prepare country COVID-19 data
├── load_data.py            # Load the CSV data into SQLite
├── app_model/
│   ├── ai.py               # AI provider settings, data context, and chat calls
│   ├── db.py               # SQLite database connection
│   ├── records.py          # Read, search, add, update, and delete data rows
│   ├── schema.py           # Database table creation
│   ├── session.py          # Login state and page access checks
│   └── users.py            # User registration, login, and password hashing
├── pages/
│   ├── 1_Data.py           # Search, filter, sort, and view records
│   ├── 2_Dashboard.py      # COVID-19 metrics, charts, and comparisons
│   ├── 3_Manage.py         # Add, edit, and delete records
│   └── 4_Ask_AI.py         # Ask questions about the dataset
├── DATA/
│   ├── raw.csv             # Downloaded source data
│   └── app.db              # SQLite database created by the app
├── tests/
│   └── test_project.py     # Automated tests for accounts, records, and AI helpers
├── .streamlit/
│   └── secrets.toml.example # Template for the local API key configuration
├── requirements.txt        # Python dependencies
└── README.md
```

## Tests

Run the automated tests from the project folder:

```powershell
python -m pytest
```

The tests use temporary databases and a fake AI client, so they do not need a real API key or make network calls.

## Security Notes

- Passwords are stored as salted bcrypt hashes, not as plain text.
- SQL query values use parameters; column names used for record operations are checked against the database columns.
- Keep API keys in the ignored secrets file or environment variables, never in source code or commits.
- Only logged-in users can access the data pages.

## Author

**Pouroushottam Ramtohul**  
Built for **CST1510**, Middlesex University.

## Acknowledgements

- **Data:** [disease.sh COVID-19 API](https://disease.sh/)
- **Libraries:** [Streamlit](https://docs.streamlit.io/), [pandas](https://pandas.pydata.org/), [requests](https://docs.python-requests.org/en/latest/), [bcrypt](https://pypi.org/project/bcrypt/), [OpenAI Python library](https://github.com/openai/openai-python), and [pytest](https://docs.pytest.org/)
- **Generative AI:** used as a support tool for investigating API issues, understanding implementation details, and refining code explanations.
