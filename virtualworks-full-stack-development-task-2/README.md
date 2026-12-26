
# Profile Card Generator

## Project Description
A full-stack web application that allows users to create profile cards by entering their name, bio, and avatar image URL.

## Features
- Create profile cards
- Name and bio validation
- HTTPS image URL validation
- Character counter
- Error messages for invalid inputs
- Safe rendering of user text

## Technologies Used
- Python
- Flask
- HTML
- CSS
- JavaScript
- Fetch API

## API Endpoint

POST /profile

## Validation Rules
- Name: Maximum 60 characters
- Bio: Maximum 280 characters
- Image URL: Maximum 500 characters
- Image URL must start with https://

## Screenshots

### Valid Profile
![Valid Profile](valid-profile.png)

### Invalid Profile
![Invalid Profile](invalid-profile.png)

## Testing
Command:
python check_profile.py

Result: 23 passed, 0 failed.

## Security
User-provided text is displayed using textContent instead of innerHTML to prevent unsafe HTML rendering.

## How to Run

1. Open the project folder.
2. Install dependencies:
   pip install -r starter/requirements.txt
3. Run the Flask application from the starter folder:
   python app.py

4. Open http://127.0.0.1:5000

## Learning Outcomes
- Flask backend development
- API integration
- Form validation
- JavaScript DOM manipulation
- Secure user input rendering
