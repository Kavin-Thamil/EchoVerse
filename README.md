# EchoVerse

A royalty-free music streaming platform built with Django, MySQL and JavaScript.

EchoVerse lets users discover, stream and manage music through a responsive interface with asynchronous interactions and personalised recommendations.

---

### Features

- **Music Streaming:** Play tracks with asynchronous audio controls.
- **Search & Discovery:** Search and filter tracks by title, artist or genre.
- **Recommendations:** Discover similar music through genre-based recommendations and listening patterns.
- **User Accounts:** Registration, authentication, session management and public profiles.
- **Media Uploads:** Upload audio tracks and cover artwork with validation and image processing.
- **Favorites:** Save tracks to a personal library without reloading the page.
- **Responsive Interface:** Dark-themed interface built with Bootstrap 5 and custom CSS.

---

### Tech Stack

**Backend:** Python, Django, Django ORM, Django Signals

**Frontend:** JavaScript (ES6+), HTML5, CSS3, Bootstrap 5

**Database:** MySQL

**Libraries & Tools:** Pillow, python-dotenv, Fetch API, Git

---

### Project Structure

```text
EchoVerse/
│
├── echoverse/       # Project configuration and settings
├── echo/            # Main application
│   ├── models.py    # Database models
│   ├── views.py     # Application logic and API endpoints
│   ├── forms.py     # Form validation
│   ├── urls.py      # URL routing
│   ├── signals.py   # Automated profile creation
│   └── templates/   # HTML templates and JavaScript
│
├── media/           # Uploaded audio and artwork
├── static/          # CSS, JavaScript and static assets
├── manage.py
└── requirements.txt
```

---

### Getting Started

#### Prerequisites

- Python 3.10+
- MySQL Server
- Git

#### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Kavin-Thamil/EchoVerse.git
cd EchoVerse
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the project root:

```env
SECRET_KEY=your_django_secret_key
DEBUG=True

DB_NAME=echoverse_db
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_HOST=127.0.0.1
DB_PORT=3306
```

**5. Apply database migrations**

```bash
python manage.py migrate
```

**6. Start the development server**

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

---

### What I Learned

- Working with relational databases and Django ORM.
- Building asynchronous frontend interactions using the Fetch API.
- Implementing authentication, sessions and user profiles.
- Handling media uploads and image processing.
- Organising application logic using Django's MVT architecture.
- Managing application secrets through environment variables.

---

### Author

**Kavin Thamil A**

[GitHub](https://github.com/Kavin-Thamil) · [LinkedIn](https://linkedin.com/in/kavinthamil) · [Email](mailto:kavinthamil01@gmail.com)
