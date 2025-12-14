# FitPlanHub

A simple fitness platform where trainers create plans and users purchase them.

## Tech Stack
- **Backend**: Python Flask, SQLAlchemy (SQLite), JWT Authentication
- **Frontend**: React (Vite), Vanilla CSS

## Setup & Run

### Backend
1. Navigate to `backend/`
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the server:
   ```bash
   python app.py
   ```
   Server runs on `http://localhost:5000`.

### Frontend
1. Navigate to `frontend/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
   App runs on `http://localhost:5173` (usually).

## Features
- **Auth**: Signup/Login as User or Trainer.
- **Trainer**: Create, Delete fitness plans.
- **User**: View plans, Subscribe (mock payment), Follow trainers.
- **Feed**: Personalized feed of followed trainers' plans.
