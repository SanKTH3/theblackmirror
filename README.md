# Smart Mirror

A full-stack smart mirror web application built with React, Vite, Node.js, and Firebase.  
The project simulates a digital smart mirror interface that displays useful real-time information such as weather data, authentication-based features, and personalized dashboard functionality.

## Preview

<img src="./assets/black-mirror-final.png" width="800"/>

---

## Demo Video

Watch the full demo here:

https://youtu.be/9iigDJJDgh0

## Features

- Modern smart mirror dashboard UI
- Real-time weather integration
- Firebase authentication and configuration
- Google OAuth integration
- Client/server architecture
- Responsive frontend built with React + Vite
- REST API backend with Node.js
- Environment variable support for secure API handling

## Tech Stack

### Frontend
- React
- Vite
- JavaScript
- MobX

### Backend
- Node.js
- Express.js

### Services & APIs
- Firebase
- Google OAuth
- OpenWeather API

## Project Structure

```bash
theblackmirror/
│
├── client/                 # Frontend application
├── server/                 # Backend API server
├── DEPLOYMENT.md           # Deployment documentation
├── package.json
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd theblackmirror
```

### 2. Install dependencies

Install root dependencies:

```bash
npm install
```

Install frontend dependencies:

```bash
cd client
npm install
```

Install backend dependencies:

```bash
cd ../server
npm install
```

## Environment Variables

This project uses environment variables for API keys and private configuration.

### Client Environment Variables

Create a file named:

```bash
client/.env
```

Copy the contents from:

```bash
client/.env.example
```

Required client variables:

```env
VITE_API_BASE_URL=
VITE_FIREBASE_API_KEY=
VITE_AUTH_DOMAIN=
VITE_PROJECT_ID=
VITE_STORAGE_BUCKET=
VITE_MESSAGING_SENDER_ID=
VITE_APP_ID=
VITE_MEASUREMENT_ID=
```

### Server Environment Variables

Create a file named:

```bash
server/.env
```

Copy the contents from:

```bash
server/.env.example
```

Required server variables:

```env
PORT=
CLIENT_URL=
OPEN_WEATHER_API=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=
```

## Running the Project

### Start frontend and backend together

From the root directory:

```bash
npm run dev
```

### Frontend

Runs on:

```bash
http://localhost:5173
```

### Backend

Runs on:

```bash
http://localhost:3000
```

## Deployment

Deployment instructions are available in:

```bash
DEPLOYMENT.md
```

## Security Notes

- Do not upload `.env` files to GitHub
- Never expose private API keys publicly
- Rotate API keys immediately if they were previously committed

## Future Improvements

- Voice assistant support
- Calendar synchronization
- Smart home integration
- Better dashboard customization
- AI-powered assistant features

## Authors

- San K
- Groupmember 2

## License

This project was developed for educational and portfolio purposes.
