# Multi User Todo Application using Django



## Description
This project is a multi-user todo application built using Django. It allows users to create, manage, and track their tasks individually. Each user has their own private task list, and tasks can be added, edited, deleted, and marked as completed.

---

## Features
- User registration and authentication
- Add, edit, and delete tasks
- Mark tasks as completed
- View only your own tasks

---

## Installation
1. Clone the repository:  
```bash
git clone https://github.com/bitayassaee/todo-django.git
```
2. Navigate to the project directory:
```bash
cd todo
```
3.Install dependencies:
```bash
pip install django
```
4.Set up the database:
```bash
python manage.py makemigrations
python manage.py migrate
```
5.Create a superuser for admin access:
```bash
python manage.py createsuperuser
```
6.Start the development server:
```bash
python manage.py runserver
```
## Usage
1. Access the application through your browser at http://localhost:8000/

2. Register as a new user or log in with an existing account

3. Add, edit, and delete your todo tasks

4. Mark tasks as completed
