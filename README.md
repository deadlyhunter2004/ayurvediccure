# AyurvediCure 🌿🧑‍⚕️🤖

![AyurvediCure](img/desktop.png)

Welcome to **AyurvediCure**, your personalized AI-ML based Ayurvedic doctor. Our platform offers a seamless and secure experience to help you manage your health with the wisdom of Ayurveda, using the latest advancements in artificial intelligence and machine learning.

## Project Overview 🌟

AyurvediCure provides users with two options for consultations:

1. **Talk to AI Doctor 🤖**: Get instant advice and recommendations from our AI-powered Ayurvedic doctor.
2. **Talk to Human Doctor 🧑‍⚕️**: Connect with a real Ayurvedic doctor for personalized consultations.

### Features 🌿

- **Personalized and Private Conversations**: All your interactions are secure and tailored to your needs.
- **Flexibility**: Switch seamlessly between AI and human doctors during your consultation.
- **Medical Records Safety**: Your medical records are stored securely and can be accessed anytime.
- **Locate Nearby Ayurvedic Doctors**: Find and connect with Ayurvedic doctors near you.

## Getting Started 🚀

To start using AyurvediCure, follow these steps:

1. **Register**: Sign up on our platform to create your account.
2. **Dashboard**: Once registered, access your personalized dashboard.
3. **Choose Your Doctor**: Select between talking to our AI doctor or a human doctor.
4. **Switch Flexibly**: Switch between AI and human doctors as needed during your consultation.
5. **Locate Doctors**: Use our tool to find nearby Ayurvedic doctors.


# AyurvediCure - Complete Setup & Run Guide

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (running on localhost:27017)
- Python 3.8+ with pip

### Packages needed:

- flask - Web framework
- pandas - Data manipulation
- numpy - Numerical operations
- tensorflow - ML model
- keras - Neural network API



### 1. Start MongoDB
```powershell
# Make sure MongoDB is running
# If installed as a service, it should auto-start
# Otherwise run:
mongod
```

### 2. Start Node.js Backend (Port 5000)
```powershell
cd backend
npm install
npm start
```

The backend will serve:
- Static files from the parent directory
- API endpoints at `/api/auth/*`
- Main page at `http://localhost:5000`

### 3. Start Python Flask ML Service (Port 5001 - Optional)
```powershell
# In a new terminal, from project root
python app.py
```

The Flask service provides:
- Disease prediction endpoint at `http://localhost:5001/predict`
- ML model training on startup

### 4. Access the Application
Open browser: `http://localhost:5000`

---

## 🔐 Authentication Flow

### Sign Up (Register)
1. Go to `http://localhost:5000` (index.html)
2. Fill in Name, Email, Password
3. Click "Sign Up"
4. User saved to MongoDB `ayurvedicure` database, `users` collection

### Sign In (Login)
1. Go to `http://localhost:5000/sign-in.html`
2. Enter Email and Password
3. Click "Sign In"
4. JWT token stored in `localStorage.authToken`
5. Redirects to `user-login.html` (dashboard)

### Protected Pages
These pages require authentication (auto-redirect to sign-in if not logged in):
- `user-login.html` - Dashboard
- `user-profile.html` - User Profile
- `user-settings.html` - Settings & Edit Profile
- `ai-chat-bot.html` - AI Doctor
- `human-doctor.html` - Human Doctor
- `prakriti-analysis.html` - Prakriti Assessment
- `prakriti-result.html` - Prakriti Results

### Logout
Click any "Log Out" link in navigation - clears tokens and redirects to sign-in

---

## 📊 Database Schema

### MongoDB Connection
```
Database: ayurvedicure
URI: mongodb://localhost:27017/ayurvedicure
```


### Access URLs
- **Main App**: http://localhost:5000
- **Sign Up**: http://localhost:5000/index.html
- **Sign In**: http://localhost:5000/sign-in.html
- **Dashboard**: http://localhost:5000/user-login.html
- **Profile**: http://localhost:5000/user-profile.html
- **Settings**: http://localhost:5000/user-settings.html
- **Debug**: http://localhost:5000/debug-profile.html


---

Thank you for choosing AyurvediCure for your Ayurvedic health needs! 🌿✨
