# Uber-Clone

# 🚀 Backend API Documentation

This project provides a **RESTful Backend API** for managing **Users and Captains (Drivers)** with secure authentication using **JWT**.  
The system includes **registration, login, authentication, profile management, and logout functionality**.

---

# 📌 Base URL

```
http://localhost:3000
```

---

# 🔐 Authentication

Protected routes require a valid **JWT Token**.

The token can be sent in two ways:

### Authorization Header

```
Authorization: Bearer <token>
```

### Cookie

```
token=<jwt_token>
```

---

# 👤 User APIs

## 1️⃣ Register User

### Endpoint

```
POST /users/register
```

### Description

Registers a new user in the system with secure password hashing.

### Headers

```
Content-Type: application/json
```

### Request Body

```json
{
  "fullName": {
    "firstName": "John",
    "lastName": "Doe"
  },
  "email": "john.doe@example.com",
  "password": "Password123"
}
```

### Validation Rules

| Field              | Type   | Requirements                                                                 |
| ------------------ | ------ | ---------------------------------------------------------------------------- |
| fullName.firstName | String | Required, minimum 2 characters                                               |
| fullName.lastName  | String | Optional                                                                     |
| email              | String | Required, valid email format                                                 |
| password           | String | Required, minimum 6 characters, must include uppercase, lowercase and number |

### Success Response (201)

```json
{
  "success": true,
  "token": "JWT_TOKEN",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "email": "john.doe@example.com",
    "fullName": {
      "firstName": "John",
      "lastName": "Doe"
    }
  }
}
```

### Error Response (400)

```json
{
  "errors": [
    {
      "param": "email",
      "msg": "Please enter a valid email"
    }
  ]
}
```

### Notes

- Passwords are hashed using **bcrypt**
- JWT token expires in **7 days**
- Email must be **unique**

---

# 2️⃣ Login User

### Endpoint

```
POST /users/login
```

### Description

Authenticates an existing user and returns a **JWT token**.

### Request Body

```json
{
  "email": "user@example.com",
  "password": "Password123"
}
```

### Success Response (200)

```json
{
  "success": true,
  "token": "JWT_TOKEN",
  "user": {
    "id": "642f1b2c9c1d2a00123abcd4",
    "email": "user@example.com",
    "fullName": {
      "firstName": "Jane",
      "lastName": "Doe"
    }
  }
}
```

### Validation Error (400)

```json
{
  "errors": [
    {
      "msg": "Email is required",
      "param": "email"
    },
    {
      "msg": "Password is required",
      "param": "password"
    }
  ]
}
```

### cURL Example

```bash
curl -X POST http://localhost:3000/users/login \
-H "Content-Type: application/json" \
-d '{"email":"user@example.com","password":"Password123"}'
```

---

# 3️⃣ Get User Profile

### Endpoint

```
GET /users/profile
```

### Description

Returns the authenticated user's profile.

### Authentication

Requires a valid **JWT Token**.

### Success Response (200)

```json
{
  "_id": "642f1b2c9c1d2a00123abcd4",
  "email": "user@example.com",
  "fullName": {
    "firstName": "Jane",
    "lastName": "Doe"
  },
  "createdAt": "2024-01-01T00:00:00.000Z",
  "updatedAt": "2024-01-02T00:00:00.000Z"
}
```

### Error

```
401 Unauthorized
```

---

# 4️⃣ Logout User

### Endpoint

```
POST /users/logout
```

### Description

Logs out the current user and invalidates the JWT token.

### Behavior

- Token is added to a **BlackListToken collection**
- Cookie token is cleared
- Blacklisted tokens expire automatically after **7 days**

### Success Response

```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

---

# 🚖 Captain APIs

Captains represent **drivers who register their vehicles in the system**.

---

# 1️⃣ Register Captain

### Endpoint

```
POST /captain/register
```

### Description

Registers a new captain account with vehicle details.

### Request Body

```json
{
  "fullName": {
    "firstName": "Ram",
    "lastName": "Kumar"
  },
  "email": "ram.kumar@truck.com",
  "password": "SecurePass123",
  "vehicle": {
    "color": "White",
    "plate": "KA01AB1234",
    "capacity": 4,
    "vehicleType": "car"
  }
}
```

### Validation Rules

| Field               | Type   | Requirements                   |
| ------------------- | ------ | ------------------------------ |
| fullName.firstName  | String | Required, minimum 3 characters |
| email               | String | Required, valid email          |
| password            | String | Required, minimum 6 characters |
| vehicle.color       | String | Required                       |
| vehicle.plate       | String | Required                       |
| vehicle.capacity    | Number | Minimum 1                      |
| vehicle.vehicleType | String | car / motorcycle / auto        |

### Success Response (201)

```json
{
  "success": true,
  "token": "JWT_TOKEN",
  "captain": {
    "id": "642f1b2c9c1d2a00123abcd5",
    "email": "ram.kumar@truck.com",
    "vehicle": {
      "color": "White",
      "plate": "KA01AB1234",
      "capacity": 4,
      "vehicleType": "car"
    }
  }
}
```

---

# 2️⃣ Captain Login

### Endpoint

```
POST /captain/login
```

### Description

Authenticates a captain and returns a **JWT token**.

### Request Body

```json
{
  "email": "ram.kumar@truck.com",
  "password": "SecurePass123"
}
```

### Success Response

```json
{
  "success": true,
  "token": "JWT_TOKEN",
  "captain": {
    "id": "642f1b2c9c1d2a00123abcd5",
    "email": "ram.kumar@truck.com",
    "fullName": {
      "firstName": "Ram",
      "lastName": "Kumar"
    }
  }
}
```

---

# 3️⃣ Captain Profile

### Endpoint

```
GET /captain/profile
```

### Description

Returns the authenticated captain's profile.

### Authentication

Requires a **valid JWT token**.

### Success Response

```json
{
  "_id": "642f1b2c9c1d2a00123abcd5",
  "email": "ram.kumar@truck.com",
  "status": "inactive",
  "vehicle": {
    "color": "White",
    "plate": "KA01AB1234",
    "capacity": 4,
    "vehicleType": "car"
  },
  "location": {
    "lat": null,
    "lng": null
  },
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

### Error

```
401 Unauthorized
```

---

# 4️⃣ Captain Logout

### Endpoint

```
POST /captain/logout
```

### Description

Logs out the captain and invalidates the JWT token.

### Behavior

- Token stored in **BlackListToken collection**
- Token expires automatically using **TTL index**
- Cookie cleared on logout

### Success Response

```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

---

# 🛠 Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcrypt
- express-validator

---

# ⚙️ Environment Variables

Create a `.env` file in the root directory.

```
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

# 👨‍💻 Author

Developed by **Rishav Kumar**
