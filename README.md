# Cyber Sarthi – Your Digital Guide

A cybersecurity awareness web application with full authentication, threat detection tools, and educational resources.

## Features

- **Authentication System**: Sign In, Sign Up, Logout with JWT
- **Database**: SQLite for user storage
- **Security**: bcrypt password hashing, rate limiting, input validation
- **Tools**: Phishing Detector, Password Generator, Password Checker, Email Breach Checker
- **Locked Content**: Quick Scan and Report Scams require login

## Project Structure

```
CyberSarthi/
├── index.html          # Home page
├── signin.html         # Sign In page
├── signup.html         # Sign Up (Get Started) page
├── style.css
├── css/
│   ├── auth.css        # Auth page styles
│   └── ...
├── js/
│   ├── main.js
│   ├── auth-pages.js   # Sign in/up form handling
│   ├── auth-state.js   # Navbar & logged-in state
│   └── utils.js
├── backend/
│   ├── server.js       # Express server
│   ├── config/
│   │   ├── db.js       # SQLite setup
│   │   └── env.js
│   ├── controllers/
│   │   └── authController.js
│   ├── models/
│   │   └── User.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── routes/
│   │   └── authRoutes.js
│   └── data/           # SQLite database (auto-created)
└── README.md
```

## Setup Instructions

### 1. Install Backend Dependencies

```bash
cd backend
npm install
```

### 2. Start the Backend Server

```bash
npm start
```

The server runs at **http://localhost:3001** by default.

### 3. Database Setup

The app uses a JSON file for storage (no SQLite native install needed). Data is stored in `backend/data/users.json`. A demo user is created on first run:

- **Email:** test@cybersarthi.com
- **Password:** Test@123456789

### 4. Run the Frontend

The backend serves the frontend. Open:

**http://localhost:3001**

Or for individual pages:
- http://localhost:3001/signin.html
- http://localhost:3001/signup.html
- http://localhost:3001/index.html

> **Note:** Authentication requires the backend server. Opening HTML files directly (file://) will not work for login/signup.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/signup | Create new account |
| POST | /api/auth/signin | Sign in |
| GET | /api/auth/me | Get current user (requires token) |
| POST | /api/auth/logout | Logout (requires token) |

## Testing Login/Signup

1. Start the backend: `cd backend && npm start`
2. Open http://localhost:3001
3. Click **Sign In** or **Get Started**
4. **Demo account:** test@cybersarthi.com / Test@123456789
5. **New account:** Use Sign Up with:
   - Name: 2–100 characters
   - Email: Valid format
   - Password: 12+ chars, uppercase, lowercase, number, symbol

## Common Error Fixes

### "Unable to connect" on Sign In/Sign Up
- Ensure the backend is running (`npm start` in backend folder)
- Use http://localhost:3001 (not file://)
- Check CORS if using a different port

### "Too many attempts"
- Rate limit: 10 attempts per 15 minutes
- Wait 15 minutes or restart the server

### npm install fails
- Check your internet connection
- Try: `npm cache clean --force` then `npm install`
- Requires Node.js 16+

### Port 3001 already in use
```bash
PORT=3002 npm start
```
Then open http://localhost:3002

## Security Notes

- Passwords are hashed with bcrypt (12 rounds)
- JWT tokens expire in 7 days
- Rate limiting on auth endpoints
- Store `JWT_SECRET` in environment for production:
  ```bash
  export JWT_SECRET=your-secure-random-secret
  ```
