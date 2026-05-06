# TRAVISTA 🌍
### Explore. Discover. Journey.

![TRAVISTA Banner](./banner.png)

TRAVISTA is a modern, AI-powered travel planning and exploration platform. It leverages advanced AI to generate personalized itineraries, provides interactive mapping experiences, and offers a seamless way to discover the world's most beautiful destinations.

## ✨ Key Features

- **🤖 AI Trip Planner**: Intelligent itinerary generation powered by Google Gemini AI, tailored to your preferences.
- **🗺️ Interactive Maps**: Real-time exploration and routing using Leaflet and interactive globes.
- **🏝️ Destination Discovery**: Curated lists and deep dives into top travel spots worldwide.
- **🔐 Secure Authentication**: Multi-layered security using Firebase and JWT-based session management.
- **📱 Responsive Design**: A premium, mobile-first experience built with Tailwind CSS and Framer Motion.
- **📄 PDF Export**: Download your AI-generated itineraries for offline access.

## 🚀 Tech Stack

### Frontend
- **Framework**: React 19 (Vite)
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Maps**: Leaflet & COBE (Globe)
- **State Management**: React Context API
- **Authentication**: Firebase Client SDK

### Backend
- **Runtime**: Node.js
- **Framework**: Express 5
- **Database**: MongoDB (Mongoose)
- **AI Engine**: Google Gemini API (@google/genai)
- **Communication**: Nodemailer & Twilio
- **Auth**: Firebase Admin & JWT

## 🛠️ Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB Atlas account
- Firebase Project
- Google AI (Gemini) API Key

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/hellseye/travista.git
   cd TRAVISTA
   ```

2. **Setup Server**:
   ```bash
   cd server
   npm install
   ```
   Create a `.env` file in the `server` directory and add your credentials:
   ```env
   PORT=5000
   MONGO_URI=your_mongodb_uri
   GEMINI_API_KEY=your_gemini_key
   FIREBASE_SERVICE_ACCOUNT=your_firebase_json
   JWT_SECRET=your_secret
   ```

3. **Setup Client**:
   ```bash
   cd ../client
   npm install
   ```
   Create a `.env` file in the `client` directory:
   ```env
   VITE_FIREBASE_CONFIG=your_firebase_config
   VITE_API_URL=http://localhost:5000
   ```

### Running Locally

1. **Start Backend**:
   ```bash
   cd server
   npm run dev
   ```

2. **Start Frontend**:
   ```bash
   cd client
   npm run dev
   ```

## 📄 License
This project is licensed under the ISC License.

---
Built with ❤️ by [Hellseye](https://github.com/hellseye)
