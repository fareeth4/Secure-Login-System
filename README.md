
# Secure Login System

## Project Description
A secure login web application developed using Python Flask and SQLite. It allows users to register, log in, and log out securely.

## Features
- User registration
- Secure password hashing using bcrypt
- User authentication
- Input validation
- SQL injection protection
- Session management
- Logout functionality
- CSRF protection

## Technologies Used
- Python
- Flask
- SQLite
- bcrypt
- HTML
- Flask-WTF

## Installation

Install the required packages:

python3 -m pip install -r requirements.txt

## Run the Project

Set the secret key:

export SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_hex(32))')"

Run:

python3 app.py

Open http://127.0.0.1:5000 in your browser.

## Project Status
Developed as part of the Thiranex Internship.
