# Arise Warriors - SecureFin 🛡️

SecureFin is a comprehensive financial security platform powered by AI and Blockchain technology. It helps users manage their finances securely, detects fraudulent transactions in real-time using Machine Learning, and provides decentralized audit logs via Blockchain.

## 🚀 Features

- **Dashboard**: Real-time financial overview and transaction history.
- **AI Fraud Detection**: Machine Learning models (Random Forest & Logistic Regression) analyze transactions for anomalies.
- **Blockchain Security**: Immutable transaction logs ensuring data integrity.
- **Wallet Integration**: User-friendly wallet for managing assets.

## 🏗️ Architecture

The project consists of three main microservices:

1.  **Frontend (`/frontend`)**: React + Vite + TailwindCSS application.
2.  **Backend (`/backend`)**: Node.js + Express + MongoDB for user management and API orchestration.
3.  **ML Service (`/ml-service`)**: FastAPI + Python for fraud detection inference.

---

## 🛠️ Setup & Installation

### Prerequisites

- [Node.js](https://nodejs.org/) (v16+)
- [Python](https://www.python.org/) (v3.9+)
- [MongoDB](https://www.mongodb.com/) (Local or Atlas)
- [PostgreSQL](https://www.postgresql.org/) (For ML Service)

### 1. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file (See env_setup_guide.txt for template)
cp env_setup_guide.txt .env 
# EDIT .env WITH YOUR CREDENTIALS!

# Run Server
npm run dev
```

### 2. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Run Dev Server
npm run dev
```

### 3. ML Service Setup

```bash
cd ml-service

# Create virtual environment (Optional but recommended)
python -m venv venv
# Windows: venv\Scripts\activate
# Mac/Linux: source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run API
uvicorn main:app --reload --port 8000
```

---

## 🔒 Environment Variables

**Backend (`backend/.env`):**
- `PORT`: Server port (default 5000)
- `MONGODB_URI`: MongoDB connection string
- `FIREBASE_*`: Firebase Admin SDK credentials for Auth

**ML Service (`ml-service/.env`):**
- `DATABASE_URL`: PostgreSQL connection string (defaults to localhost if unset)

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.
