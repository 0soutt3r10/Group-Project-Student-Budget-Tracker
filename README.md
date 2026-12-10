Read me 
Project description
The project will be a web-based student budget application that was built with python and Streamlit. This is used to help students manage their finances, track expenses, and stay on top of their budgets to reduce any financial stress.  
Project purpose
The purpose of this project is to help students manage their finances. Budgeting can be difficult to handle alone, so this software is designed to help make the process easer and reduce stress. 
Main features 
-	Adding expenses
-	Delete expenses 
-	Edit expenses
-	View expenses
-	Categorise expenses 
-	Weekly budget calculator 

Technical requirements 
Programming language used: Python 
Libraries: Pytest, Streamlit 

Installation instructions 
1.	Make sure Python is installed 
2.	Download the application 
3.	Install the current libraries 
Running the application
 From the project folder, run with “streamlit run app.py”
How to use the application 
1.	Start application 
2.	Select an option from the main menu by clicking on the left screen which corresponded to what task needs to be done.  
a.	Add an expense 
b.	View 
c.	Edit 
d.	Delete
e.	Quit
3.	Adding or editing (A or C) enter the required valid data when prompted by the application 
4.	Viewing (B) Displays your saved data 
5.	Deleting (D) allows you to remove expenses you no longer need
6.	Quitting (E) Once done clicking exit  to exit the application 
For weekly budget calculator 
1.	Start application 
2.	Enter the current balance 
3.	Enter how many weeks
4.	Enter the “rent to set aside” 
5.	This will give you the total after rent and how much a week 
6.	SELECT if you would like to budget your money with our recommended service or create your own 
7.	If you created your own, select your own categories
8.	Once done click complete set up
9.	This would give all your expenses 
10.	If more mioeny added click on the burger menu and add the extra funds 
Project files 
File	Purpose
groupprojectstreamlit.py	Main Streamlit application and menu
GroupProject.ipynb	Jupyter notebook used to develop the expense functions (add, edit, delete)
.devcontainer/	Dev Container configuration for a ready-made development environment
README.md	Project documentation
groupproject.py	The weekly budget calculator 

Deployment 
The app can be used by running locally with Streamlit, as described. To make it available online, it can be deployed on the Streamlit Community Cloud, allowing all students to use the application 
Limitations 
-Expenses can be tracked; there is no budget limit or alert 
-There is no way to create accounts 
-No charts or summaries 
Future improvements
-Weekly total: this would show how much was spent each week
-Graph: this shows a visual of spending by category and over time 
-Comparisons for each week: this shows a comparison from one week to another 
-Link 2 software together 
Maintenance 
-	Testing: Run automated test using pytest before any changes have been made to keep application running 
-	Dependences: Periodically update python and libraires to maintain combability and security 
-	Data backups: Regularly back up data to prevent data loss 
-	Bug fixes: Monitor user feedback and resolve any errors 
