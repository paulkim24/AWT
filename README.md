# AWT - Authentication with Tokens

A lightweight Express.js server demonstrating JWT-based authentication with HTTP-only cookie storage for secure session management.

## Key Features

- **JWT Authentication**: Secure token-based authentication system with configurable expiration
- **Cookie-Based Storage**: HTTP-only cookies to prevent XSS attacks and enhance security
- **Protected Routes**: Middleware-based route protection for authenticated endpoints
- **RESTful API**: Clean API design with login, logout, and protected resource access
- **Express.js Middleware**: Demonstrates custom authentication middleware implementation

## Technologies Used

- **Language**: JavaScript (Node.js)
- **Framework**: Express.js v5.1.0
- **Libraries**: 
  - `jsonwebtoken` - JWT token generation and verification
  - `cookie-parser` - HTTP cookie parsing middleware
  - `express` - Fast, unopinionated web framework

## Quick Start

```bash
# Clone the repository
git clone <your-repo-url>
cd AWT

# Install dependencies
npm install

# Start the server
node index.js
```

The server will start on `http://localhost:3000`

## Usage

### Login
```bash
curl -X POST http://localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"username": "paul", "password": "kim"}' \
  -c cookies.txt
```

### Access Protected Route
```bash
curl -X GET http://localhost:3000/protected \
  -b cookies.txt
```

### Logout
```bash
curl -X POST http://localhost:3000/logout \
  -b cookies.txt
```

### API Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/login` | Authenticate user and receive JWT token | No |
| GET | `/protected` | Access protected resource | Yes |
| POST | `/logout` | Clear authentication cookie | No |

---

**Note**: This is a demonstration project. In production, use environment variables for secrets, implement proper password hashing (bcrypt), and enable HTTPS for secure cookies.

