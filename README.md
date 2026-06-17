🏥 Hospital Management System

A simple Hospital Management System developed using Python and MySQL. This project helps manage hospital operations such as patient admission/discharge, staff management, and user authentication through a menu-driven console application.

📌 Features
🔐 User Authentication
User Registration (Sign Up)
User Login (Sign In)
Secure access to hospital records
👨‍⚕️ Administration Management
View Doctor Details
Add New Doctors
Delete Doctor Records
View Nurse Details
Add New Nurses
Delete Nurse Records
Manage Other Hospital Staff
🏥 Patient Management
Add New Patients
View Patient Records
Discharge Patients
Maintain Patient Database
💾 Database Management
Automatic Database Creation
Automatic Table Creation
MySQL Integration
CRUD Operations (Create, Read, Update, Delete)
🛠️ Technologies Used
Python 3
MySQL Database
mysql-connector-python
📂 Database Structure

The system automatically creates the following tables:

Table Name	Description
user_data	Stores login credentials
patient_details	Stores patient information
doctor_details	Stores doctor records
nurse_details	Stores nurse records
other_workers_details	Stores hospital staff details
🚀 Installation
1. Clone the Repository
git clone https://github.com/yourusername/hospital-management-system.git
cd hospital-management-system
2. Install Required Package
pip install mysql-connector-python
3. Setup MySQL

Make sure MySQL Server is installed and running.

Update the MySQL credentials in the Python file if required:

mysql.connector.connect(
    host="localhost",
    user="root",
    passwd="your_password"
)
4. Run the Project
python "HOSPITAL MANAGEMENT SYSTEM.py"
📖 How It Works
Start the application.
Register a new account or log in.
Choose between:
Administration
Patient Management
Perform desired operations:
Add/View/Delete Staff
Add/View/Discharge Patients
Data is stored permanently in MySQL database.
📸 Project Modules
Administration Module
Doctor Management
Nurse Management
Staff Management
Patient Module
Patient Admission
Patient Records
Patient Discharge
Authentication Module
User Registration
User Login
User Logout
