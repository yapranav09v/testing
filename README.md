# Authentication & Onboarding System

A complete, production-ready authentication and onboarding system built with React (frontend) and FastAPI (backend), featuring email/password authentication, Google OAuth, multi-step onboarding, and role-based access control.

## 🚀 Features

- **Authentication Methods**
  - Email/password signup and login
  - Google OAuth integration
  - JWT-based authentication with access and refresh tokens
  - Secure token storage and automatic refresh

- **Onboarding Flow**
  - Multi-step onboarding process
  - Persistent onboarding data storage
  - Seamless user experience

- **Role-based Access**
  - User and Admin roles
  - Protected routes based on authentication status
  - Secure API endpoints

- **Production Ready**
  - Docker containerization
  - Environment-based configuration
  - CORS setup for cross-origin requests
  - PostgreSQL database

## 🛠️ Tech Stack

### Backend
- **FastAPI** - Modern, fast web framework for building APIs
- **SQLAlchemy** - SQL toolkit and ORM
- **PostgreSQL** - Production-ready relational database
- **JWT** - JSON Web Tokens for authentication
- **Passlib** - Password hashing
- **Google OAuth2** - Social authentication

### Frontend
- **React 18** - UI library
- **TailwindCSS** - Utility-first CSS framework
- **React Router v6** - Client-side routing
- **Axios** - HTTP client with interceptors
- **@react-oauth/google** - Google OAuth integration

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **Vite** - Fast build tool for React

## 📁 Project Structure

```
project-root/
├── backend/
│   ├── main.py                 # FastAPI app initialization
│   ├── database.py             # Database configuration
│   ├── models.py               # SQLAlchemy models
│   ├── requirements.txt        # Python dependencies
│   ├── Dockerfile              # Backend container
│   ├── routes/
│   │   ├── auth.py            # Authentication endpoints
│   │   └── user.py            # User management endpoints
│   ├── core/
│   │   ├── config.py          # Environment configuration
│   │   └── security.py        # JWT and security utilities
│   └── services/
│       └── google_auth.py     # Google OAuth verification
├── frontend/
│   ├── src/
│   │   ├── App.jsx            # Main React app
│   │   ├── main.jsx           # App entry point
│   │   ├── index.css          # Global styles
│   │   ├── utils/
│   │   │   └── api.js         # Axios configuration
│   │   └── pages/
│   │       ├── Login.jsx      # Login page
│   │       ├── Signup.jsx     # Signup page
│   │       ├── Onboarding.jsx # Onboarding flow
│   │       └── Dashboard.jsx  # User dashboard
│   ├── package.json           # Node dependencies
│   ├── Dockerfile             # Frontend container
│   ├── vite.config.js         # Vite configuration
│   ├── tailwind.config.js     # Tailwind configuration
│   └── index.html             # HTML template
├── docker-compose.yml         # Docker orchestration
├── .env.example               # Environment variables template
└── README.md                  # This file
```

## 🚀 Quick Start

### Prerequisites

- Docker and Docker Compose
- Google OAuth credentials (for Google login)

### 1. Clone and Setup

```bash
# Clone the repository
git clone <repository-url>
cd auth-onboarding-system

# Copy environment file
cp .env.example .env
```

### 2. Configure Environment

Edit `.env` file with your settings:

```env
# Database
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/auth_app

# JWT
SECRET_KEY=your-super-secret-key-change-this-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# Google OAuth (get from Google Cloud Console)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret

# CORS
CORS_ORIGINS=http://localhost:5173,http://localhost:3000

# Frontend
VITE_API_URL=http://localhost:8000
VITE_GOOGLE_CLIENT_ID=your-google-client-id
```

### 3. Run with Docker Compose

```bash
# Build and start services
docker-compose up --build

# Or run in background
docker-compose up -d --build
```

The application will be available at:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs

### 4. Local Development

#### Backend

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run development server
uvicorn main:app --reload
```

#### Frontend

```bash
cd frontend

# Install dependencies
npm install

# Run development server
npm run dev
```

## 🔧 Configuration

### Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URIs:
   - For development: `http://localhost:5173`
   - For production: your domain
6. Copy Client ID and Client Secret to `.env`

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | Database connection string | `postgresql+asyncpg://postgres:postgres@localhost:5432/auth_app` |
| `SECRET_KEY` | JWT signing key | Required |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID | Required for Google login |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret | Required for Google login |
| `CORS_ORIGINS` | Allowed CORS origins | `http://localhost:5173,http://localhost:3000` |

## 📡 API Endpoints

### Authentication
- `POST /auth/signup` - User registration
- `POST /auth/login` - User login
- `POST /auth/google` - Google OAuth login
- `POST /auth/refresh` - Refresh access token
- `GET /auth/me` - Get current user info

### User Management
- `GET /user/profile` - Get user profile
- `PUT /user/profile` - Update user profile
- `GET /user/onboarding` - Get onboarding status
- `POST /user/onboarding` - Update onboarding data

## 🚀 Deployment

### Backend (Render)

1. Connect your GitHub repository to Render
2. Create a new Web Service
3. Set build command: `pip install -r requirements.txt`
4. Set start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add environment variables
6. Deploy

### Frontend (Vercel)

1. Connect your GitHub repository to Vercel
2. Vercel will auto-detect React app
3. Add environment variables
4. Deploy

### Database

The application uses PostgreSQL. The database is automatically created when using Docker Compose. For production deployments, ensure you have a PostgreSQL database instance and update the `DATABASE_URL` environment variable accordingly.

## 🧪 Testing

### Backend Tests

```bash
cd backend
pip install pytest httpx
pytest
```

### Frontend Tests

```bash
cd frontend
npm test
```

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details"# testing" 
