
#  ChatGPT Clone — Full-Stack AI Chatbot

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js)
![Express](https://img.shields.io/badge/Express.js-Framework-black)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?logo=openai)
![Redux](https://img.shields.io/badge/Redux-State_Management-764ABC)
![License](https://img.shields.io/badge/License-MIT-green)

## Project Overview

ChatGPT Clone is a full-stack AI-powered conversational web application based on the MERN stack. It integrates the OpenAI API to generate intelligent, context-aware responses to user queries through an interactive chat interface.

The application combines modern frontend development, backend API services, database management, user authentication, and generative AI integration to provide a conversational experience inspired by ChatGPT.

## key Features

### AI Chat Functionality

- AI-powered conversational responses
- Natural language interaction
- OpenAI API integration
- Multiple conversation sessions
- Persistent conversation history
- Automatic chat saving
- New conversation creation

### User Authentication

- User registration and login
- Google OAuth authentication
- JWT-based authentication
- Password recovery functionality
- User account management
- Protected routes

### User Interface

- Interactive chat interface
- Responsive web design
- Light and dark themes
- Conversation sidebar
- Global state management
- Progressive Web App (PWA) support

## Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend | React.js |
| Backend | Node.js |
| Web Framework | Express.js |
| Database | MongoDB |
| AI Integration | OpenAI API |
| State Management | Redux Toolkit |
| Authentication | JWT, Google OAuth |
| Styling | SCSS |
| Build Tool | Vite |
| Programming Language | JavaScript |
| Version Control | Git and GitHub |

##  System Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Redux State Management]
    B --> D[Express REST API]
    D --> E[Authentication Middleware]
    D --> F[OpenAI API]
    D --> G[(MongoDB Database)]
    F --> H[AI Generated Response]
    H --> D
    D --> B
```

The application follows a client-server architecture. The React frontend communicates with the Node.js backend through RESTful APIs. The backend manages authentication, database operations, conversation storage, and communication with the OpenAI API.


##  Project Structure

```text
ChatGPT/
├── client/              # Frontend application
├── server/              # Backend API and services
├── .gitignore           # Git exclusion rules
├── LICENSE              # Project license
└── README.md            # Project documentation
```

### Frontend Module

Responsible for rendering the user interface, managing application state, displaying AI responses, and handling user interactions.

### Backend Module

Responsible for processing API requests, authenticating users, managing conversations, communicating with the AI API, and interacting with MongoDB.

## Application Workflow

1. The user registers or logs into the application.
2. The authentication system verifies the user.
3. The user creates a conversation and enters a prompt.
4. The frontend sends the request to the backend API.
5. The backend communicates with the OpenAI API.
6. The AI-generated response is returned to the frontend.
7. The conversation is stored in MongoDB.
8. The user can access previous conversation history.

##  Installation and Setup

### Prerequisites

- Node.js
- npm
- Git
- MongoDB
- OpenAI API key
- Google OAuth credentials for Google authentication

### 1. Download the Repository

Clone the repository using its GitHub URL or download the source code as a ZIP file.

Extract the project and open it in Visual Studio Code.

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Install Backend Dependencies

```bash
cd ../server
npm install
```

### 4. Configure Environment Variables

Create the required `.env` files and configure the following services:

- MongoDB connection URI
- OpenAI API key
- JWT secret
- Google OAuth credentials
- Frontend and backend URLs
- Server port
- Email service credentials, if required

Refer to the source code and original project documentation for the exact environment variable names.

Never upload private API keys or database credentials to GitHub.

### 5. Run the Application

Start the frontend and backend in separate terminals using the scripts defined in their respective `package.json` files.

For example, if a development script is available:

```bash
npm run dev
```

Open the localhost URL displayed in the terminal.

## Authentication and Security

The application incorporates authentication mechanisms designed to manage user access and protect private conversations.

- JWT-based authentication
- Google OAuth integration
- Protected API endpoints
- User-specific conversation management
- Environment-based credential configuration

API keys should remain on the backend and must not be exposed through frontend code.

##  Project Objectives

- Understand full-stack application development.
- Integrate generative AI with web applications.
- Implement RESTful API communication.
- Understand user authentication and authorization.
- Manage persistent conversation data.
- Implement centralized state management.
- Explore modern conversational AI architecture.


##  Core Concepts

- MERN Stack Development
- Generative Artificial Intelligence
- Large Language Models
- Prompt Processing
- RESTful APIs
- Client-Server Architecture
- NoSQL Database Management
- JWT Authentication
- OAuth Authentication
- Global State Management
- Asynchronous JavaScript

##  Future Enhancements

- Voice-based interaction
- Document upload and analysis
- AI-generated image support
- Markdown and code syntax highlighting
- Conversation search
- Multiple AI model selection
- Streaming AI responses
- Multilingual conversation support
- Retrieval-Augmented Generation (RAG)
- Export conversations as PDF
- Automated testing
- Cloud deployment

## Project Status

This repository is maintained as an educational and portfolio project exploring full-stack development and generative AI integration.

Environment configuration, API compatibility, authentication, and end-to-end functionality should be tested before production deployment.

OpenAI API usage may involve additional charges.


##  Repository Maintainer

**Swati Sardar**

GitHub: [sardarswati2027-ji](https://github.com/sardarswati2027-ji)


