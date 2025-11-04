# 🔐 FastAPI Authentication System

A simple and secure **JWT-based Authentication System** built with **FastAPI** and **SQLite**.  
This project includes user registration, login, token refresh, and protected routes.

---

## 🚀 Features

✅ User Registration (with password hashing using `bcrypt`)  
✅ Secure Login (JWT access & refresh tokens)  
✅ Protected Routes (authorization using Bearer token)  
✅ Token Refresh endpoint  
✅ Modular file structure (production-ready)  
✅ Swagger UI for testing all endpoints  

---

## 🗂️ Project Structure

```

fastapi-auth-system/
│
├── app/
│   ├── **init**.py
│   ├── main.py           # FastAPI app entry
│   ├── database.py       # SQLite connection + session
│   ├── models.py         # SQLAlchemy models
│   ├── schemas.py        # Pydantic schemas
│   ├── auth.py           # Token creation / DB dependency
│   ├── utils.py          # Password hashing utilities
│
└── requirements.txt

````

---

## ⚙️ Installation

### 1️⃣ Clone this repository

```bash
git clone https://github.com/<your-username>/fastapi-auth-system.git
cd fastapi-auth-system
````

### 2️⃣ Create a virtual environment

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

If you haven’t generated `requirements.txt`, you can install manually:

```bash
pip install fastapi uvicorn sqlalchemy passlib[bcrypt] python-jose
```

---

## ▶️ Running the App

```bash
uvicorn app.main:app --reload
```

Visit your local docs at:
👉 [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

## 🔑 API Endpoints

| Method | Endpoint     | Description            | Auth Required   |
| ------ | ------------ | ---------------------- | --------------- |
| POST   | `/register`  | Register a new user    | ❌               |
| POST   | `/login`     | Login and get tokens   | ❌               |
| GET    | `/protected` | Access secured route   | ✅ Access Token  |
| POST   | `/refresh`   | Refresh access token   | ✅ Refresh Token |
| POST   | `/logout`    | (Optional) Logout user | ❌               |

---

## 🧠 Example Flow

### 🔹 1. Register

```json
POST /register
{
  "username": "safi",
  "email": "safi@example.com",
  "password": "mypassword"
}
```

✅ Response:

```json
{ "msg": "User created successfully!" }
```

---

### 🔹 2. Login

```json
POST /login
{
  "email": "safi@example.com",
  "password": "mypassword"
}
```

✅ Response:

```json
{
  "access_token": "<ACCESS_TOKEN>",
  "refresh_token": "<REFRESH_TOKEN>",
  "token_type": "bearer"
}
```

---

### 🔹 3. Protected Route

Use the **access token** in Swagger Authorize popup:

```
Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

✅ Response:

```json
{ "message": "Welcome safi!" }
```

---

### 🔹 4. Refresh Token

```json
POST /refresh
{
  "refresh_token": "<REFRESH_TOKEN>"
}
```

✅ Response:

```json
{
  "access_token": "<NEW_ACCESS_TOKEN>"
}
```

---

## 🛠️ Tech Stack

* **FastAPI** – web framework
* **SQLAlchemy** – ORM for database
* **SQLite** – lightweight database
* **Passlib (bcrypt)** – password hashing
* **Python-JOSE** – JWT generation & verification

---

## 📷 Swagger UI Screenshot

![Swagger UI Screenshot](docs/swagger_ui.png)

---

## 🧩 Future Improvements

* Add email verification
* Integrate role-based access (Admin/User)
* Store revoked tokens in Redis for logout handling
* Add OAuth2 social logins (Google, GitHub)

---


