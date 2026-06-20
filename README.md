# 🎵 Music Streaming Backend API

A backend-only music management system built with **Node.js**, **Express.js**, **MongoDB**, **JWT Authentication**, and **ImageKit**.

The project provides secure authentication and complete song management functionality, allowing users to create, view, update, and delete songs while storing media assets through ImageKit.

---

# 🚀 Features

### Authentication

* User Registration
* User Login
* JWT Authentication
* Protected Routes
* Cookie-Based Authentication
* User Authorization

### Song Management

* Create Songs
* View All Songs
* View Individual Songs
* Update Song Details
* Delete Songs
* Song Metadata Management

### Media Management

* Image Upload Support
* ImageKit Integration
* Cloud-Based Asset Storage
* Optimized Media Delivery

### Security

* JWT Authentication
* Protected Endpoints
* Authorization Middleware
* Secure Cookie Handling
* User Access Validation

---

# 📌 API Endpoints

## Authentication

### Register User

```http
POST /api/auth/register
```

Creates a new user account.

---

### Login User

```http
POST /api/auth/login
```

Authenticates a user and generates authentication credentials.

---

### Logout User

```http
POST /api/auth/logout
```

Logs out the authenticated user.

---

## Songs

### Create Song

```http
POST /api/music
```

Creates a new song entry and uploads associated assets.

---

### Get All Songs

```http
GET /api/music
```

Returns all available songs.

---

### Get Single Song

```http
GET /api/music/:id
```

Returns details of a specific song.

---

### Update Song

```http
PUT /api/music/:id
```

Updates existing song information.

---

### Delete Song

```http
DELETE /api/music/:id
```

Removes a song from the platform.

---

# 🎼 Application Workflow

```text
User Registers
      ↓
User Logs In
      ↓
JWT Token Generated
      ↓
Access Protected Routes
      ↓
Create Song
      ↓
Upload Assets via ImageKit
      ↓
Store Song Data in MongoDB
      ↓
Manage Music Catalog
```

---

# ☁️ ImageKit Integration

The project uses ImageKit for media storage and delivery.

### Benefits

* Cloud Asset Storage
* Fast Content Delivery
* Optimized Media URLs
* Simplified File Management
* Scalable Asset Hosting

---

# 🔒 Security Features

### JWT Authentication

Protected routes require a valid JWT token.

### Authorization

Only authenticated users can access protected resources.

### Cookie Handling

Authentication credentials are securely managed through cookies.

### Route Protection

Unauthorized requests are blocked through middleware validation.

---

# ⚡ Backend Concepts Demonstrated

### Authentication

* JWT Tokens
* Authorization Middleware
* Protected Routes

### Database Design

* User Management
* Song Management
* Resource Relationships

### Cloud Services

* ImageKit Integration
* Media Upload Handling

### API Development

* REST Architecture
* CRUD Operations
* Error Handling
* Request Validation

---

# 🛠️ Tech Stack

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication

* JWT
* Cookies

### Cloud Storage

* ImageKit

### Middleware

* Express Middleware
* Cookie Parser

---

# 📦 Environment Variables

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key

IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key

IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
```

---

# 📈 Learning Outcomes

This project demonstrates practical backend development skills including:

* Authentication Systems
* REST API Development
* MongoDB Data Modeling
* Cloud Asset Management
* CRUD Operations
* Middleware Architecture
* Protected Routes
* API Security
* Third-Party Service Integration

---

# 🎯 Project Level

**Intermediate Backend Project**

This project extends beyond basic CRUD APIs by introducing:

* Authentication & Authorization
* Cloud Media Management
* ImageKit Integration
* Protected Resources
* MongoDB Relationships
* Real-World Backend Workflows

It serves as a strong intermediate backend portfolio project and demonstrates concepts commonly used in modern SaaS and media applications.

# License

This project is available under the MIT License.