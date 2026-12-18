# Personal Blog

A simple personal blogging application built with **Django**. It allows users to publish blog posts, organize content using tags, and filter posts based on selected tags.

## Features

- Create and manage blog posts.
- Organize posts using tags.
- Filter blog posts by tags.
- View individual blog posts.
- Simple and clean interface for reading blog content.

## Tech Stack

- **Backend:** Python, Django
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript
- **Tagging:** Django Taggit

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd <project-directory>
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the virtual environment:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Create a superuser

```bash
python manage.py createsuperuser
```

### 6. Run the development server

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

## Project Structure

```text
blog/
├── manage.py
├── requirements.txt
├── blog/              # Project configuration
├── posts/             # Blog application
├── templates/         # HTML templates
└── static/            # CSS, JavaScript, and images
```

## License

This project is intended for personal use and learning purposes.
