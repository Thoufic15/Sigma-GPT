# Sigma-GPT – AI Powered Chat Application

Sigma-GPT is a full-stack AI-powered chat application that provides an interactive conversational experience through a modern web interface.

## Features

- User Registration and Login
- Secure User Authentication
- Interactive AI Chat Interface
- Chat History Management
- User Profile Management
- Settings Management
- Backend API Integration
- Database Integration

## Tech Stack

**Frontend**
- React.js
- Vite
- HTML
- CSS
- JavaScript

**Backend**
- Node.js
- Express.js
- REST APIs

**Database**
- MongoDB

**Authentication**
- JSON Web Tokens (JWT)

**AI Integration**
- Google Gemini API

## Project Structure

```text
Sigma-GPT/
├── Backend/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── server.js
│
├── Frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── .gitignore
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Thoufic15/Sigma-GPT.git
cd Sigma-GPT
```

### 2. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file and configure the required environment variables.

Start the backend:

```bash
npm start
```

### 3. Frontend Setup

Open another terminal:

```bash
cd Frontend
npm install
npm run dev
```

## Application Architecture

The application follows a frontend-backend architecture. The React frontend communicates with the Express backend through API endpoints. The backend handles authentication, database operations, and AI-related requests.

## Future Enhancements

- Improved chat experience
- Additional AI-powered features
- Enhanced user interface
- Better chat management

## Acknowledgements

This repository contains an existing implementation that is being studied and extended. Original project authorship and applicable licensing terms are acknowledged.
