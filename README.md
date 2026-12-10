# Student Budget Application

---

## Project description

The project will be a web-based student budget application that was built with python and Streamlit. This is used to help students manage their finances, track expenses, and stay on top of their budgets to reduce any financial stress.

---

## Project purpose

The purpose of this project is to help students manage their finances. Budgeting can be difficult to handle alone, so this software is designed to help make the process easer and reduce stress.

---

## Main features

- Adding expenses
- Delete expenses
- Edit expenses
- View expenses
- Categorise expenses
- Weekly budget calculator

---

## Technical requirements

- **Programming language used:** Python
- **Libraries:** Pytest, Streamlit

---

## Installation instructions

1. Make sure Python is installed
2. Download the application
3. Install the current libraries

---

## Running the application

From the project folder, run with:

    streamlit run app.py

---

## How to use the application

1. Start the application
2. Enter a current budget in £
3. Enter how many weeks to last
4. Enter rent aside lower than current balance
5. Select either the recommended Uni student budget or Custom
6. If custom add categories
7. Click complete setup
8. If extra funds enter the amount on the burger menu
9. Click deposit& auto-budget
10. If need to add expense click add expense on menu
11. Enter details and cost
12. To see expense go to view, Edit & delete expenses
13. If need to reset click “Reset Budget & Restart Setup”

---

## Project files

- **`groupprojectstreamlit.py`** — Main Streamlit application and menu
- **`GroupProject.ipynb`** — Jupyter notebook used to develop the expense functions (add, edit, delete)
- **`.devcontainer/`** — Dev Container configuration for a ready-made development environment
- **`README.md`** — Project documentation
- **`groupproject.py`** — The weekly budget calculator

---

## Deployment

The app can be used by running locally with Streamlit, as described. To make it available online, it can be deployed on the Streamlit Community Cloud, allowing all students to use the application.

---

## Limitations

- Expenses can be tracked; there is no budget limit or alert
- There is no way to create accounts
- No charts or summaries

---

## Future improvements

- **Weekly total:** this would show how much was spent each week
- **Graph:** this shows a visual of spending by category and over time
- **Comparisons for each week:** this shows a comparison from one week to another

---

## Maintenance

- **Testing:** Run automated test using pytest before any changes have been made to keep application running
- **Dependences:** Periodically update python and libraires to maintain combability and security
- **Data backups:** Regularly back up data to prevent data loss
- **Bug fixes:** Monitor user feedback and resolve any errors
