# Task 4 – REST API with Flask

This project is a simple REST API built using Flask that performs CRUD operations on user data stored in memory.

## Features

- Create, Read, Update, and Delete users
- In-memory data storage (Python list)
- JSON-based API using Flask

## Requirements

- Python 3.x
- Flask

## How to Run

1. Install Flask:

    ```bash
    pip install flask
    ```

2. Run the app:

    ```bash
    python app.py
    ```

3. Open your browser or Postman and go to:

    ```
    http://localhost:5000/users
    ```

## API Endpoints

| Method | Endpoint         | Description         |
|--------|------------------|---------------------|
| GET    | /users           | Get all users       |
| GET    | /users/<id>      | Get user by ID      |
| POST   | /users           | Add new user        |
| PUT    | /users/<id>      | Update user by ID   |
| DELETE | /users/<id>      | Delete user by ID   |

## Sample JSON

```json
{
  "name": "Alice",
  "email": "alice@example.com"
}
