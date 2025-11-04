# Full Stack Application - FastAPI + React + MongoDB

A modern full-stack web application built with FastAPI (Python), React, and MongoDB.

## 🏗️ Project Structure

```
/app/
├── backend/              # FastAPI backend server
│   ├── server.py        # Main FastAPI application
│   ├── requirements.txt # Python dependencies
│   └── .env            # Backend environment variables
├── frontend/            # React frontend application
│   ├── src/            # React source code
│   ├── public/         # Static assets
│   ├── package.json    # Node.js dependencies
│   └── .env           # Frontend environment variables
└── tests/              # Test files
```

## 🚀 Quick Start

### Prerequisites

- **Python 3.8+** installed
- **Node.js 16+** and **Yarn** installed
- **MongoDB** running locally or a MongoDB connection string

### 1. Clone/Download the Project

Download this project to your local machine.

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create a virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
# Copy .env.example to .env and update values
cp .env.example .env

# Edit .env file with your settings:
# MONGO_URL=mongodb://localhost:27017
# DB_NAME=your_database_name
# CORS_ORIGINS=http://localhost:3000

# Start the backend server
uvicorn server:app --reload --host 0.0.0.0 --port 8001
```

Backend will run at: `http://localhost:8001`

### 3. Frontend Setup

```bash
# Navigate to frontend directory (in a new terminal)
cd frontend

# Install dependencies
yarn install

# Configure environment variables
# Copy .env.example to .env and update values
cp .env.example .env

# Edit .env file:
# REACT_APP_BACKEND_URL=http://localhost:8001

# Start the development server
yarn start
```

Frontend will run at: `http://localhost:3000`

### 4. MongoDB Setup

**Option 1: Local MongoDB**
```bash
# Install MongoDB Community Edition
# Visit: https://www.mongodb.com/docs/manual/installation/

# Start MongoDB service
# On Windows:
net start MongoDB

# On macOS:
brew services start mongodb-community

# On Linux:
sudo systemctl start mongod
```

**Option 2: MongoDB Atlas (Cloud)**
1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Get your connection string
4. Update `MONGO_URL` in `backend/.env`

## 📝 Environment Variables

### Backend (.env)
```
MONGO_URL=mongodb://localhost:27017
DB_NAME=test_database
CORS_ORIGINS=http://localhost:3000
```

### Frontend (.env)
```
REACT_APP_BACKEND_URL=http://localhost:8001
```

## 🛠️ Available Scripts

### Backend
```bash
# Start development server
uvicorn server:app --reload --host 0.0.0.0 --port 8001

# Run tests
pytest

# Format code
black .

# Lint code
flake8 .
```

### Frontend
```bash
# Start development server
yarn start

# Build for production
yarn build

# Run tests
yarn test
```

## 📚 API Documentation

Once the backend is running, visit:
- Swagger UI: `http://localhost:8001/docs`
- ReDoc: `http://localhost:8001/redoc`

## 🔧 Tech Stack

### Backend
- **FastAPI** - Modern Python web framework
- **Motor** - Async MongoDB driver
- **Pydantic** - Data validation
- **Uvicorn** - ASGI server

### Frontend
- **React 19** - UI library
- **React Router** - Routing
- **Axios** - HTTP client
- **Tailwind CSS** - Styling
- **Radix UI** - Component library

### Database
- **MongoDB** - NoSQL database

## 🎨 VS Code Setup

Open the `app.code-workspace` file in VS Code for an optimized development experience with:
- Recommended extensions
- Workspace settings
- Debugging configurations

## 🐛 Troubleshooting

### Backend won't start
- Ensure Python virtual environment is activated
- Check if MongoDB is running: `mongosh` or `mongo`
- Verify `MONGO_URL` in `.env` is correct
- Check if port 8001 is available

### Frontend won't start
- Delete `node_modules` and run `yarn install` again
- Clear yarn cache: `yarn cache clean`
- Check if port 3000 is available

### CORS errors
- Ensure `CORS_ORIGINS` in backend `.env` includes your frontend URL
- Check `REACT_APP_BACKEND_URL` in frontend `.env` is correct

### MongoDB connection errors
- Verify MongoDB service is running
- Check connection string format in `MONGO_URL`
- For MongoDB Atlas, ensure IP whitelist is configured

## 📦 Deployment

### Backend Deployment Options
- **Heroku** - Easy deployment with MongoDB add-on
- **Railway** - Simple deployment with auto-scaling
- **AWS/GCP/Azure** - Full control with cloud providers
- **DigitalOcean App Platform** - Managed deployment

### Frontend Deployment Options
- **Vercel** - Optimized for React apps
- **Netlify** - Simple static hosting
- **AWS S3 + CloudFront** - Scalable static hosting

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 💬 Support

For support, please open an issue in the repository.
