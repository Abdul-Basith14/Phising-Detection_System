# 🛡️ Phishing Detector AI

A full-stack AI-powered phishing website detection system built with MERN stack and Python machine learning.

## 🌟 Features

- **Real-time URL Analysis**: Instantly analyze URLs for phishing indicators
- **Machine Learning Detection**: Advanced Random Forest classifier with 40+ features
- **Modern Web Interface**: React-based UI with responsive design
- **RESTful API**: Express.js backend with MongoDB storage
- **ML Microservice**: FastAPI service for machine learning predictions
- **Comprehensive Logging**: Track predictions and system health
- **Scalable Architecture**: Microservices ready for cloud deployment

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React Client  │    │  Express Server │    │   Python ML API │
│   (Frontend)    │◄──►│   (Backend)     │◄──►│   (ML Service)  │
│   Port 3000     │    │   Port 5000     │    │   Port 8000     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌─────────────────┐
                       │    MongoDB      │
                       │   (Database)    │
                       └─────────────────┘
```

## 📋 Prerequisites

- **Node.js** (v16+ recommended)
- **Python** (v3.8+ recommended)
- **MongoDB** (local or Atlas)
- **Git**

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd phishing-detector-ai
```

### 2. Set Up Environment Variables

Copy the template files and configure:

```bash
# Backend environment
cp server/.env.template server/.env

# ML API environment  
cp ml-api/.env.template ml-api/.env
```

Edit the `.env` files with your configuration (see [Environment Configuration](#-environment-configuration)).

### 3. Install Dependencies

#### Backend (Express Server)
```bash
cd server
npm install
```

#### Frontend (React Client)
```bash
cd ../client
npm install
```

#### ML API (Python Service)
```bash
cd ../ml-api
pip install -r requirements.txt
# or with conda:
# conda create -n phishing-detector python=3.9
# conda activate phishing-detector
# pip install -r requirements.txt
```

### 4. Prepare ML Model

Generate training data and train the model:

```bash
cd ml-api
python scripts/data_collection.py
python scripts/train_model.py
```

### 5. Start Services

Open 4 terminal windows and run:

```bash
# Terminal 1: Start MongoDB (if local)
mongod

# Terminal 2: Start ML API
cd ml-api
python main.py

# Terminal 3: Start Express Backend
cd server
npm run dev

# Terminal 4: Start React Frontend
cd client
npm start
```

### 6. Access the Application

- **Web Interface**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **ML API Docs**: http://localhost:8000/docs
- **MongoDB**: mongodb://localhost:27017

## 🔧 Environment Configuration

### Backend (.env)
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/phishing_detector
ML_API_URL=http://localhost:8000
ML_API_ENDPOINT=/predict
CORS_ORIGIN=http://localhost:3000
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### ML API (.env)
```env
APP_NAME=Phishing Detection ML API
DEBUG=True
HOST=0.0.0.0
PORT=8000
MODEL_PATH=./models/phishing_model.pkl
CORS_ORIGINS=["http://localhost:3000", "http://localhost:5000"]
LOG_LEVEL=INFO
```

## 🧪 Testing the System

### Test with Sample URLs

**Legitimate URLs** (should show as SAFE):
- https://www.google.com
- https://www.github.com
- https://www.paypal.com

**Suspicious Patterns** (may show as DANGEROUS):
- http://paypal-security-alert.tk/login
- https://google-account-verify.ml/signin
- http://192.168.1.100/facebook/login.php

### API Testing with cURL

```bash
# Test ML API directly
curl -X POST "http://localhost:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.google.com"}'

# Test Express API
curl -X POST "http://localhost:5000/api/predict" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.google.com"}'

# Check health status
curl http://localhost:8000/health
curl http://localhost:5000/api/health
```

## 📊 Machine Learning Details

### Features Extracted (40+ features)

The system analyzes URLs using multiple categories of features:

**URL Structure Features:**
- Length metrics (URL, hostname, path)
- Character analysis (dots, dashes, special characters)
- Security indicators (HTTPS usage, IP addresses)

**Content Features:**
- Brand keyword detection (PayPal, Amazon, etc.)
- Action words (login, verify, urgent)
- Suspicious patterns (URL shorteners, encoding)

**Domain Analysis:**
- TLD analysis (suspicious extensions)
- Subdomain patterns
- Port usage patterns

### Model Performance

The Random Forest model typically achieves:
- **Accuracy**: 95-98%
- **Precision**: 92-96%
- **Recall**: 90-95%
- **F1-Score**: 91-95%


## 🔍 API Documentation

### Express Backend Endpoints

#### POST /api/predict
Analyze a URL for phishing.

```json
// Request
{
  "url": "https://example.com"
}

// Response
{
  "url": "https://example.com",
  "prediction": false,
  "confidence": 0.95,
  "processingTime": 245,
  "success": true
}
```

### ML API Endpoints

#### POST /predict
Direct ML prediction.


## 🛠️ Development

### Project Structure
```
phishing-detector-ai/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # React components
│   │   └── App.js         # Main app component
│   └── package.json
├── server/                 # Express backend
│   ├── models/            # MongoDB schemas
│   ├── routes/            # API routes
│   ├── middleware/        # Express middleware
│   └── server.js         # Main server file
├── ml-api/                # Python ML service
│   ├── scripts/           # Data & training scripts
│   ├── utils/             # Feature extraction
│   ├── models/            # Trained ML models
│   └── main.py           # FastAPI application
└── README.md
```


## 🔒 Security Considerations

- **Input Validation**: All URLs are validated before processing
- **Rate Limiting**: API endpoints are rate-limited
- **CORS Configuration**: Properly configured for production
- **Environment Variables**: Sensitive data in `.env` files


**Happy Detecting! 🛡️**
