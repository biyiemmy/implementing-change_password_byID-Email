# FastAPI Password Management API

A backend project demonstrating user registration, login, secure password hashing, and password updates using **FastAPI, SQLAlchemy, MySQL, and bcrypt**.

The project explores how to securely store user passwords, verify existing credentials, and update passwords by identifying users through either their unique ID or email address.

## Features

- **User Registration:** Create new user accounts with name, email, and password.
- **Password Hashing:** Hash passwords using bcrypt before storing them in the database.
- **User Login:** Authenticate users by verifying their email and password.
- **Password Verification:** Validate a user's current password before allowing an update.
- **Change Password by ID:** Update a user's password using their unique user ID.
- **Change Password by Email:** Update a user's password using their email address.
- **Product Management:** Basic CRUD operations for managing products.
- **MySQL Integration:** Persist application data using MySQL and SQLAlchemy ORM.
- **API Documentation:** Interactive API documentation provided by FastAPI.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| FastAPI | REST API framework |
| MySQL | Relational database |
| SQLAlchemy | Database ORM |
| bcrypt | Password hashing and verification |
| Pydantic | Request validation and response schemas |
| Uvicorn | ASGI server |

## Project Structure

```text
implementing-change_password_byID-Email/
│
├── auth.py          # Password hashing and verification
├── database.py      # MySQL connection and SQLAlchemy configuration
├── main.py          # FastAPI application and API endpoints
├── models.py        # SQLAlchemy database models
├── schemas.py       # Pydantic request and response schemas
├── task.md          # Original password-change assignment
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/biyiemmy/implementing-change_password_byID-Email.git
```

Navigate into the project directory:

```bash
cd implementing-change_password_byID-Email
```

### 2. Create a Virtual Environment

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy pymysql bcrypt
```

### 4. Configure MySQL

Make sure MySQL is installed and running.

Create the database:

```sql
CREATE DATABASE naija_backend;
```

The database connection is configured in `database.py`:

```python
DATABASE_URL = "mysql+pymysql://root:@localhost:3306/naija_backend"
```

Update the connection string if your MySQL username, password, host, or database configuration differs.

**Note:** The current connection string uses the `root` account with an empty password.

### 5. Create Database Tables

Run:

```bash
python models.py
```

This creates the `products` and `users` tables using SQLAlchemy's `Base.metadata.create_all()`.

### 6. Start the Development Server

```bash
uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

## API Endpoints

### Authentication and User Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register a new user |
| POST | `/login` | Authenticate a user |
| PUT | `/users/{user_id}/password` | Change password using user ID |
| PUT | `/users/password?email=user@example.com` | Change password using email |

### Product Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/products` | Retrieve all products |
| GET | `/products/{product_id}` | Retrieve a product by ID |
| POST | `/products` | Create a product |
| PUT | `/products/{product_id}` | Update a product |
| DELETE | `/products/{product_id}` | Delete a product |

## Password Management

### 1. User Registration

**Endpoint:** `POST /register`

Example request:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePassword123"
}
```

The application hashes the supplied password using bcrypt before saving it to the database.

The original plaintext password is never stored in the `password_hash` column.

### 2. User Login

**Endpoint:** `POST /login`

Example request:

```json
{
  "email": "john@example.com",
  "password": "SecurePassword123"
}
```

The application retrieves the user by email and verifies the supplied password against the stored bcrypt hash.

Successful authentication returns an access-token-shaped response.

### 3. Change Password Using User ID

**Endpoint:** `PUT /users/{user_id}/password`

Example:

```text
PUT /users/1/password
```

Request body:

```json
{
  "old_password": "SecurePassword123",
  "new_password": "NewSecurePassword456"
}
```

The endpoint:

1. Retrieves the user using their ID.
2. Checks whether the user exists.
3. Verifies the current password using bcrypt.
4. Hashes the new password.
5. Updates the user's `password_hash` in MySQL.
6. Commits the changes to the database.

### 4. Change Password Using Email

**Endpoint:** `PUT /users/password`

Example:

```text
PUT /users/password?email=john@example.com
```

Request body:

```json
{
  "old_password": "NewSecurePassword456",
  "new_password": "AnotherSecurePassword789"
}
```

This endpoint follows the same password verification and hashing process but retrieves the user using their email address instead of their ID.

Both password-change endpoints return:

```json
{
  "message": "Password changed successfully"
}
```

## Password Security

This project uses bcrypt to handle password security.

Two functions are implemented in `auth.py`:

- `hash_password()`: Generates a salted bcrypt hash from a plaintext password.
- `verify_password()`: Checks whether a supplied password matches an existing bcrypt hash.

Example:

```python
hashed = hash_password("SecurePassword123")

is_valid = verify_password(
    "SecurePassword123",
    hashed
)
```

The verification function returns `True` when the password matches and `False` otherwise.

## Interactive API Documentation

FastAPI automatically generates interactive API documentation.

Once the development server is running, visit:

- **Swagger UI:** http://127.0.0.1:8000/docs
- **ReDoc:** http://127.0.0.1:8000/redoc

You can use Swagger UI to explore the endpoints, submit requests, and inspect API responses without needing a separate API client.

## Important Security Considerations

This repository is a learning project demonstrating password management concepts.

Before using it in production, several improvements are necessary:

- Implement proper authentication and JWT access tokens.
- Require authenticated user identity for password changes instead of trusting a supplied ID or email.
- Add password-strength validation.
- Use environment variables for database credentials.
- Add rate limiting to authentication endpoints.
- Use HTTPS in production.
- Add automated tests for authentication and password management.

**Note:** The current login endpoint returns a placeholder token rather than a cryptographically signed JWT. The password-change endpoints verify the existing password but do not independently authenticate the user's identity.

## Learning Objectives

Through this project, I explored:

- Connecting FastAPI applications to MySQL.
- Working with SQLAlchemy models and database queries.
- Validating API requests with Pydantic.
- Hashing and verifying passwords with bcrypt.
- Implementing user registration and login.
- Updating database records using SQLAlchemy.
- Understanding the difference between identifying a user by ID and identifying them by email.

## Author

**Emmanuel Adebiyi**

- GitHub: [@biyiemmy](https://github.com/biyiemmy)

---

If you find this project useful, feel free to explore the repository and build upon it.