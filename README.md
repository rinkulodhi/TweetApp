# Tweet App – Django

A simple social media web application built using Python and Django. Users can register, log in, create tweets, view posts, update their own tweets, and delete them.

## Features

- User Registration and Login
- User Logout
- Create, Read, Update and Delete Tweets (CRUD)
- Users can edit and delete their own tweets
- Authentication and Authorization
- Responsive user interface

## Technologies Used

- Python
- Django
- HTML
- CSS
- Bootstrap
- SQLite

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open the project folder:

   ```bash
   cd tweet-app
   ```

3. Create a virtual environment:

   ```bash
   python -m venv venv
   ```

4. Activate the virtual environment:

   ```bash
   venv\Scripts\activate
   ```

5. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Apply migrations:

   ```bash
   python manage.py migrate
   ```

7. Run the development server:

   ```bash
   python manage.py runserver
   ```

8. Open in your browser:

   ```text
   http://127.0.0.1:8000/
   ```

## Project Structure

```text
tweet-app/
│
├── manage.py
├── requirements.txt
├── db.sqlite3
│
├── app/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── templates/
│
└── README.md
```

## Purpose

This project was developed to practice Django fundamentals, authentication, database operations, CRUD functionality, and web application development.

## Author

**Rinku Babu Lodhi**

- GitHub: https://github.com/rk2144
- LinkedIn: https://www.linkedin.com/in/rinku-babu-lodhi-289181191/
