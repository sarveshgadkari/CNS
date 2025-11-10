# Simple Secure Login Website

A single-page secure login system demonstrating password protection against cracking attacks using bcrypt hashing.

## Features

- ✅ bcrypt password hashing with automatic salt generation
- ✅ Secure password verification
- ✅ Protection against plain-text password storage
- ✅ Input validation for empty fields
- ✅ Beautiful minimal design with centered card UI
- ✅ Success/error message display

## Tech Stack

- **Python** (Flask)
- **bcrypt** (for password hashing)
- **HTML + CSS** (for frontend)

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

## Running the Application

1. Start the Flask server:
```bash
python app.py
```

2. Open your browser and navigate to:
```
http://localhost:5000
```

## Usage

1. **Register**: Enter a username and password, then click "Register"
   - The password will be hashed using bcrypt and stored securely
   
2. **Login**: Enter your registered username and password, then click "Login"
   - The system will verify the password against the stored hash

## Security Features

- **bcrypt Hashing**: All passwords are hashed with bcrypt, which includes automatic salt generation
- **No Plain-Text Storage**: Passwords are never stored in plain text
- **Input Validation**: Empty fields are validated before processing
- **Secure Verification**: Password verification uses bcrypt's built-in comparison function

## Project Structure

```
cns/
├── app.py                 # Flask backend application
├── requirements.txt       # Python dependencies
├── templates/
│   └── index.html        # Single-page HTML template
├── static/
│   └── style.css        # CSS styling
└── README.md            # This file
```

## Notes

- This is a demonstration project. In production, use a proper database instead of in-memory storage
- Change the `secret_key` in `app.py` for production use
- Consider adding rate limiting and other security measures for production deployment

