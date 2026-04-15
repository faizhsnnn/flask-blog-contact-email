## Flask Blog with API Integration and Contact Email

This project is an updated version of the Flask API-powered blog application.

The blog dynamically fetches posts from an external API and renders them using Jinja templates. In this updated version, the project also includes a functional contact form that sends emails using SMTP.

Sensitive credentials such as email and password are stored securely using environment variables with python-dotenv.

This project was built as part of the #90DaysOfCode challenge to practice backend development concepts including API integration, form handling, email automation, and environment variable management.

---

## Technologies Used

Python  
Flask  
Requests  
SMTP (smtplib)  
python-dotenv  
HTML5  
CSS3  
Bootstrap  
Jinja2 Templating  

---

## Key Concepts Demonstrated

Fetching blog data from an external API

Processing JSON data in Flask

Dynamic routing using URL parameters

Rendering dynamic pages using Jinja templates

Handling form submissions with Flask request methods

Sending emails using SMTP

Managing sensitive credentials using environment variables

Building multi-page Flask web applications

---

## Project Structure

```
project/
│
├── main.py
├── .env
│
├── templates/
│   ├── header.html
│   ├── footer.html
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   └── post.html
│
├── static/
│   ├── assets/
│   │   └── img/
│   ├── css/
│   │   └── styles.css
│   └── js/
│       └── scripts.js
```

---

## Environment Variables

Create a `.env` file in the root directory:

```
EMAIL=your_email@gmail.com
PASSWORD=your_app_password
EMAIL2=receiver_email@gmail.com
```

These variables store the email credentials used by the contact form to send messages.

---

## Installation

Install required dependencies

```
pip install flask
pip install requests
pip install python-dotenv
```

---

## Run

```
python main.py
```

Open your browser and navigate to

```
http://127.0.0.1:5000
```

---

## Application Workflow

1. Flask fetches blog posts from an external API
2. Posts are displayed dynamically on the homepage
3. Each blog post links to its own page
4. Users can submit the contact form
5. Flask processes the form data
6. The application sends the message using SMTP email

---

## Why This Project Matters

This updated version demonstrates how real-world web applications handle user interaction and backend automation.

It combines several backend concepts including API integration, form processing, email automation, and secure credential management.

---

## Author

Faiz Hasan  
Python Automation & Backend Developer
