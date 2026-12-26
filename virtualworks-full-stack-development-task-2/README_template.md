
# Profile Card Generator

A full-stack web application that allows users to create profile cards by entering their name, bio, and avatar image URL.

## Screenshots

### Valid Profile
![Valid Profile](valid-profile.png)

### Invalid Profile
![Invalid Profile](invalid-profile.png)

## Built With
- Python
- Flask
- HTML
- CSS
- JavaScript
- Fetch API

## Run on Your Computer

Requirements: Python 3.10 or newer.

### Windows

```bash
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```

Open http://127.0.0.1:5000

## API

| Method | Endpoint | Description |
|---|---|---|
| POST | /profile | Validate and create a profile |

## Validation Rules

- Name: Maximum 60 characters.
- Bio: Maximum 280 characters.
- Image URL: Maximum 500 characters.
- Image URL must use HTTPS.

## Testing

Run the following command:

```bash
python check_profile.py
```

Test result: 23 passed, 0 failed.

## Security

User-provided text is displayed using textContent to prevent HTML injection.

## What I Learned

- Flask API development
- Frontend and backend integration
- Form validation
- JavaScript Fetch API
- Safe rendering of user input
