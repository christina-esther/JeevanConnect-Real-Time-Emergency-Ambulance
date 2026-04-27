# 🚑 Jeevan Connect  
### Real-Time Emergency Ambulance & Hospital Response Platform

**Jeevan Connect** is an intelligent emergency response system built to save time when every second matters. It connects **citizens, ambulance drivers, hospitals, and dispatch teams** through one real-time platform for faster medical assistance.

Designed with live tracking, smart nearest-driver allocation, hospital bed updates, and instant SOS dispatching.

---

## 🌍 Vision

To create a smarter and faster emergency ecosystem where people can request life-saving help instantly and hospitals can prepare before the patient arrives.

---

## ✨ Core Highlights

✅ OTP-based Citizen Authentication  
✅ Real-Time SOS Creation  
✅ Smart Nearest Ambulance Matching  
✅ Live Driver Tracking  
✅ Hospital Discovery System  
✅ Hospital Login & Bed Capacity Updates  
✅ Admin Dispatch Dashboard  
✅ Real-Time Notifications using Socket.IO  
✅ MongoDB Data Persistence  

---

# 🧠 How The System Works

### 👤 Citizen Side
1. User logs in using OTP verification  
2. Sends SOS request with live location  
3. System finds nearest available ambulance  
4. Live tracking starts instantly  
5. Hospital gets prepared before arrival  

### 🚑 Driver Side
- Receives emergency request in real time  
- Accept / Reject dispatch  
- Navigate to patient location  
- Update status live  

### 🏥 Hospital Side
- Secure login panel  
- Update ICU / General / Emergency bed availability  
- Receive incoming patient alerts  

### 🛠️ Admin Side
- Monitor all active emergencies  
- Track ambulances  
- Manage dispatch flow  
- Data migration / analytics tools  

---

# ⚡ Smart Matching Engine

The system uses the **Haversine Formula** to calculate the nearest available ambulance based on latitude and longitude.

### Why It Matters:
- Fast emergency dispatching  
- Accurate nearby matching  
- Works instantly without heavy APIs  
- Reliable in real-time systems  

---

# 🗂️ Project Structure

```text
JEEVAN-CONNECT/
│── frontend/
│   ├── index.html
│   ├── citizen-dashboard.html
│   ├── ambulance-driver-dashboard.html
│   ├── hospital-dashboard.html
│   └── admin-dashboard.html
│
│── backend/
│   ├── server.js
│   ├── package.json
│   ├── .env.example
│   ├── scripts/
│   └── hospital datasets
│
└── README.md
````

---

# 💻 Technology Stack

## Frontend

* HTML5
* CSS3
* JavaScript
* Socket.IO Client
* Google Maps API

## Backend

* Node.js
* Express.js
* Socket.IO
* MongoDB
* Mongoose
* JWT Authentication
* bcryptjs
* Helmet
* Rate Limiter

---

# 🔥 Major Features

## 🚨 Emergency SOS Module

* One-click emergency alert
* Real-time ambulance dispatch
* Status updates

## 📍 Live Tracking

* Driver location updates
* Ambulance route visualization
* ETA monitoring

## 🏥 Hospital Finder

Multi-source hospital search:

1. Google Places API
2. Local Hospital Database
3. OpenStreetMap
4. Backup Mock Data

## 🛏️ Bed Management

Hospitals can update:

* ICU Beds
* General Beds
* Low Acuity Beds
* Total Beds

## 🔔 Real-Time Events

Powered by Socket.IO:

* New SOS alerts
* Driver acceptance
* Driver movement
* Hospital assigned
* Mission completed

---

# 🗃️ Database Collections

### Users

Citizen profiles, medical info, phone auth

### Drivers

Driver details, ambulance info, live status

### Emergencies

Complete emergency lifecycle records

### Hospitals

Hospital profiles, location, facilities, bed counts

---

# 🔐 Security Features

✅ JWT Authentication
✅ Password Hashing
✅ Helmet Protection
✅ API Rate Limiting
✅ Environment Variable Protection

---

# ⚙️ Installation Guide

## 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/jeevan-connect.git
cd jeevan-connect
```

## 2️⃣ Install Backend Packages

```bash
cd backend
npm install
```

## 3️⃣ Create Environment File

```env
PORT=5000
MONGODB_URI=your_mongodb_url
JWT_SECRET=your_secret_key
GOOGLE_MAPS_API_KEY=your_key
TWILIO_ACCOUNT_SID=your_sid
TWILIO_AUTH_TOKEN=your_token
```

## 4️⃣ Run Server

```bash
npm start
```

---

# 🌐 Default URL

```text
http://localhost:5000
```

---

# 🚀 Future Improvements

* AI Emergency Severity Prediction
* Voice Activated SOS
* Multi-language Support
* Blood Bank Integration
* Real-Time Traffic ETA Dispatching
* Driver Mobile App
* Health Record Integration

---

# 🎯 Real World Impact

Jeevan Connect solves one of the biggest healthcare problems:

> Delay in emergency response.

This platform can help reduce ambulance waiting time and improve survival chances during critical moments.

---

# 🤝 Contribution

Contributions are welcome.

```bash
Fork → Improve → Commit → Pull Request
```

---

# 📜 License

Open-source project for educational and innovation purposes.

---

# ❤️ Built With Purpose

Technology should not only connect devices.
It should save lives.

**Jeevan Connect is built for that mission.**

```
```
