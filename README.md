# Green Pulse

Green Pulse is an AI-powered agriculture web application that helps farmers access crop guidance, plant disease diagnosis, soil analysis, weather information, market listings, and an agriculture-focused chatbot.

## Features

- Firebase email/password and Google authentication
- Gemini AI agriculture chatbot (English, Hindi, Tamil, Hinglish, and Tanglish)
- Crop strategy generation with planting, cost, yield, and revenue guidance
- Plant disease detection from uploaded images
- Soil analysis from uploaded images
- Weather forecasts using OpenWeatherMap
- Farmer marketplace for browsing and uploading produce
- Responsive frontend pages for desktop and mobile

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Flask, Python
- **AI:** Google Gemini API
- **Authentication and Database:** Firebase Authentication and Firestore
- **Weather:** OpenWeatherMap API
- **Optional server file:** Node.js, Express, and Twilio

## Project Structure

```text
GREEN PULSE/
|-- app.py                  # Flask backend and AI API endpoints
|-- server.js               # Optional Twilio OTP server example
|-- frontend/
|   |-- index.html          # Welcome and authentication page
|   |-- home.html           # Main dashboard
|   |-- chatbot.html        # AI agriculture chatbot
|   |-- crop-recommend.html # AI crop strategy page
|   |-- disease.html        # Plant disease diagnosis
|   |-- soil.html           # Soil image analysis
|   |-- weather.html        # Weather information
|   |-- market.html         # Marketplace
|   |-- firebase-config.js  # Firebase client configuration
|   `-- .env                # API environment file
`-- README.md
```

## Prerequisites

- Python 3.9 or later
- A Google Gemini API key
- A Firebase project
- An OpenWeatherMap API key
- Node.js and npm (only for `server.js`)

## Installation

1. Clone the repository:

```bash
git clone https://github.com/veerakumar2512/GREEN-PULSE.git
cd GREEN-PULSE
```

2. Install the Python dependencies:

```bash
pip install flask flask-cors python-dotenv requests
```

3. Create or update `frontend/.env`:

```env
gemini_api_key=YOUR_GEMINI_API_KEY
```

4. Update `frontend/firebase-config.js` with the configuration from Firebase Console.

5. Update the weather API key in `frontend/weather.html`:

```javascript
const API_KEY = 'YOUR_OPENWEATHERMAP_API_KEY';
```

## Run the Application

Start the Flask backend:

```bash
python app.py
```

Open `http://localhost:5000` in a browser.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/predict-disease` | Analyze an uploaded crop image |
| `POST` | `/analyze-soil` | Analyze an uploaded soil image |
| `POST` | `/crop-strategy` | Generate a crop and cost strategy |
| `POST` | `/chat` | Send a query to the agriculture chatbot |

## Security Notes

- Never commit real API keys or credentials to source control.
- Restrict Firebase services and API keys in their respective provider consoles.
- Rotate any credentials that have already been exposed in a public repository.
- The optional `server.js` file contains example Twilio credentials and OTP logic. Replace placeholders before use and do not use it as a production authentication service.

## License

No license is currently included. Add a license file before using this project for distribution.
