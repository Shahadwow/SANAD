# SANAD

SANAD is an incident reporting system that helps Hajj pilgrims get help quickly. Pilgrims report problems at smart kiosks, and volunteers receive and handle the reports through a mobile app.

## The Problem
During Hajj, millions of pilgrims who speak different languages need help finding facilities and holy sites, and reporting emergencies. SANAD gives them a simple way to ask for help, and gives volunteers a clear view of who needs help and where.

## How It Works
1. **Identify:** The pilgrim scans their Nusuk card at a kiosk, or registers with their phone number.
2. **Report:** The pilgrim chooses a language and a type of help, then describes the problem by text or voice.
3. **Classify:** AI turns voice reports into text and sorts each report as medical, security or lost items.
4. **Respond:** Volunteers see new reports in the app, accept them, and update their status until they are resolved.

## Features
- Kiosk web interface in Arabic and English
- Nusuk card scanning and phone registration
- Voice and text reports
- AI speech-to-text and report classification, with a keyword-based backup
- Automatic translation of reports
- Volunteer app with login, live report list, report details and status tracking
- Live map of kiosks and reports
- Secure volunteer accounts with password hashing and token-based login

## Tech Stack
- **Kiosk:** HTML, CSS, JavaScript, Leaflet maps
- **Volunteer app:** React Native, TypeScript
- **Backend:** Node.js, Express, MongoDB
- **AI service:** Python, Flask, Whisper, scikit-learn

## Project Structure
- `sanad/` – Node.js backend and kiosk web interface
- `sanad/backendAI/` – Python AI service for speech-to-text and classification
- `SeniorProject-main/` – React Native volunteer app

## Running Locally
The backend reads these settings from a `.env` file in the project root:

```
MONGO_URI=your-mongodb-connection-string
JWT_SECRET=your-secret
```

The trained classification model file (`.pkl`) is not included in this repository.

## My Role
I built the kiosk interface, the volunteer mobile app and the Node.js backend, including the database design, the API and the connection to the AI service. My teammates built the AI models.
