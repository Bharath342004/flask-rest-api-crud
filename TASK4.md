# Questions

### What is a REST API?  
A REST API (Representational State Transfer Application Programming Interface) is a web service that uses HTTP methods to perform CRUD (Create, Read, Update, Delete) operations on resources, typically exchanging data in JSON or XML format.

### What is Flask?  
Flask is a lightweight and flexible Python web framework used for building web applications and APIs quickly and easily.

### What are HTTP methods used in REST API?  
The common HTTP methods are: GET (retrieve data), POST (create new data), PUT (update existing data), and DELETE (delete data).

### What is CRUD operation?  
CRUD stands for Create, Read, Update, and Delete — the basic operations to manage data in applications.

### How to run a Flask application?  
Run your Flask app using the terminal command: `python app.py`. Make sure your `app.py` file contains the `app.run()` statement inside the main guard.

### How to send data to a Flask API?  
Data is sent as JSON in the request body, usually via POST or PUT requests, with the header `Content-Type: application/json`.

### What does the `@app.route` decorator do?  
It binds a URL route (endpoint) to a Python function that executes when that endpoint is accessed.

### What is JSON?  
JSON (JavaScript Object Notation) is a lightweight data format that's easy to read and write, commonly used to send data between a client and server.

### What is the difference between PUT and POST?  
POST is used to create new resources. PUT is used to update existing resources or create them if they don’t exist.

### Why is data stored in memory in the app not persistent?  
Data stored in memory (e.g., in a Python list) exists only while the server runs. Once the server stops, all data is lost because it is not saved to any external database or file.
