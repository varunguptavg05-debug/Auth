# 🔐 Auth Backend Project

This project is a **Node.js + Express authentication backend** with JWT-based authentication, cookie support, error handling, and token refreshing.  
It follows a clean and modular structure, making it easy to extend and integrate with frontend applications.  

---

## 🚀 Features

- **User Registration & Login**
  - Secure password handling with hashing.
  - Validation for required fields.
  - Unique email & username enforcement.

- **JWT Authentication**
  - Generates **Access Token** and **Refresh Token** for secure sessions.
  - Refresh token stored in DB for added security.
  - Automatic token refresh endpoint.

- **Secure Cookie Management**
  - HttpOnly and Secure cookies to prevent XSS attacks.
  - Stores access & refresh tokens safely.

- **User Logout**
  - Refresh token invalidation.
  - Cookie clearing on logout.

- **Centralized Error Handling**
  - Custom `ApiError` class for structured error messages.
  - Global error middleware to handle all server-side errors.

- **Standardized API Response**
  - Consistent response format using `ApiResponse`.

- **Async Handler Utility**
  - Wraps async controllers to avoid repetitive `try/catch`.

- **MongoDB Integration**
  - User data stored in MongoDB using Mongoose models.
  - Refresh token stored per user for session tracking.

---

## 📂 Project Structure

