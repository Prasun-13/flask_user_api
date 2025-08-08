# Flask User API

This is a simple REST API built with Flask to manage user data using in-memory storage.

## Features
- Add user (POST /users)
- View all users (GET /users)
- View user by ID (GET /users/<id>)
- Update user (PUT /users/<id>)
- Delete user (DELETE /users/<id>)

## Tech Stack
- Python
- Flask
- Postman (for testing)

## How to Run
1. Install Flask:
   ```bash
   pip install flask
   ```
2. Run the app:
   ```bash
   python app.py
   ```
3. Open Postman and test the endpoints at:
   ```
   http://localhost:5000/users
   ```

## Author
Prasun Kumar
