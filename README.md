Blog Platform with Comments

A full-stack blogging platform developed as part of the Thiranex Internship – Task 4.

Features

- User registration, login, and logout
- Secure password hashing
- Create, read, edit, and delete blog posts
- Users can edit or delete only their own posts
- Comment section for signed-in users
- RESTful APIs for posts and comments
- SQLite database integration
- Responsive layout for desktop and mobile

Technology Stack

- Frontend: HTML5, CSS3
- Backend: Python and Flask
- Database: SQLite
- Authentication: Werkzeug password hashing and Flask sessions
- Tools: Google Colab and GitHub

Project Structure

Blog_Platform_with_Comments/
├── app.py
├── requirements.txt
├── Procfile
├── README.md
├── blog.db (created automatically)
├── templates/
│   ├── index.html
│   ├── auth.html
│   ├── editor.html
│   └── post.html
└── static/
    └── style.css

Run Locally

1. Install Python 3.10 or later.
2. Install dependencies:

pip install -r requirements.txt

3. Start the application:

python app.py

4. Open the browser:

http://127.0.0.1:5000

5. Register an account, log in, and publish a post.

REST API Endpoints

Method| Endpoint| Description
GET| "/api/posts"| List all posts
POST| "/api/posts"| Create a post
GET| "/api/posts/<id>"| Get one post
PUT| "/api/posts/<id>"| Edit own post
DELETE| "/api/posts/<id>"| Delete own post
GET| "/api/posts/<id>/comments"| List comments
POST| "/api/posts/<id>/comments"| Add a comment

Database Tables

- Users – Stores account details and password hashes.
- Posts – Stores blog post title, content, author, and timestamps.
- Comments – Stores comment text, author, related post, and timestamp.

Expected Outcome

A working blogging platform demonstrating full-stack development, content management, user authentication, REST API integration, database operations, and user interaction through comments.

Deployment Notes

A Procfile is included for compatible hosting platforms. Configure a secure secret key and persistent database storage before deployment.

Author

[Student Name]

Thiranex Internship
Task 4 – Blog Platform with Comments
