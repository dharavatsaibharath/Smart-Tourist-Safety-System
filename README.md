# 🛡️ Smart Tourist Safety System

A full-stack pilot platform for **tourist safety monitoring**. A control-room admin can register tourists, track their live GPS location on a map, detect when they leave a safe area or enter a risky zone, manage incidents, coordinate police and hospital units, and send email alerts.

Built with **React, Node.js, Express and MongoDB**.

## 🚀 Features

- **Admin authentication:** login, forgot password and reset password by email
- **Tourist management:** register, list, update and delete tourists
- **Live GPS tracking:** API endpoints that accept latitude and longitude from a mobile app
- **Location history:** every GPS update is stored with speed, accuracy and zone status
- **Geofencing:** polygon safe, restricted and sensitive zones, with automatic inside/outside detection
- **Risk levels:** low, medium or high risk is calculated from the zone a tourist is in
- **Live monitoring map:** tourist markers, protected boundaries and risk zones (Leaflet + OpenStreetMap)
- **Incident management:** create, prioritize, acknowledge, respond to and resolve incidents
- **Response units:** directory of police stations and hospitals
- **Email alerts:** manual alerts, plus a scheduled job that warns tourists who are outside a safe zone or high-risk
- **Analytics and reports:** dashboard metrics and CSV export
- **Device token registration:** ready for future Android push notifications

## 🛠 Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS, React Router, Axios |
| Maps | Leaflet, React-Leaflet, OpenStreetMap |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose (GeoJSON + `2dsphere` indexes) |
| Security | JWT, bcrypt, Helmet, CORS, express-rate-limit |
| Email | Nodemailer (Gmail SMTP) |

## 🧭 How It Works

```
Mobile app / GPS client
   → POST /api/gps/update
   → validate tourist and coordinates
   → calculate speed (Haversine distance)
   → check active zone polygons (MongoDB $geoIntersects)
   → save location history
   → update tourist's location, zone status and risk level
   → admin dashboard reads the live data
```

- A point **outside every active zone** is marked `outside` with **high** risk.
- A point inside a **safe** zone is `inside`.
- A point inside a **restricted** or **sensitive** zone stays `outside`, with that zone's risk level.
- A tourist is **online** if the last GPS ping was within 5 minutes.

## 📁 Project Structure

```
Smart_Tourist_Safety_System
├── backend
│   ├── config/          database connection
│   ├── controllers/     request handlers
│   ├── middleware/      JWT middleware
│   ├── models/          Admin, Tourist, Zone, LocationHistory, Incident, ResponseUnit
│   ├── routes/          API route definitions
│   ├── utils/           geo helpers, email, scheduled jobs
│   └── index.js         server entry point
└── frontend
    └── src
        ├── components/  dashboards, map, incidents, tourists, operations
        ├── pages/       login, password reset, admin dashboard
        ├── layouts/     monitoring page
        ├── services/    Axios API wrappers
        └── constants/   curated map regions
```

## ⚙ Getting Started

### Prerequisites

- Node.js 18 or newer
- MongoDB (local or MongoDB Atlas)
- A Gmail account with an app password (only needed for email alerts)

### 1. Install dependencies

```bash
cd backend
npm install

cd ../frontend
npm install
```

### 2. Create `backend/.env`

```env
JWT_SECRET=your_secret_key
MONGO_URI=mongodb://127.0.0.1:27017/smart_tourist
PORT=5000
EMAIL=yourgmail@gmail.com
EMAIL_PASSWORD=your_gmail_app_password
ALERT_JOB_INTERVAL_MS=300000
ALERT_COOLDOWN_MS=300000
```

> ⚠ Never upload your `.env` file to GitHub.

### 3. Run the project

Start the backend (http://localhost:5000):

```bash
cd backend
npm run dev
```

Start the frontend (http://127.0.0.1:3000):

```bash
cd frontend
npm run dev
```

### 4. Log in

On first start the backend creates a default admin:

| Email | Password |
|---|---|
| admin@gmail.com | admin123 |

> Change this password before using the project for anything real.

## 🔌 API Overview

| Group | Base path | Examples |
|---|---|---|
| Auth | `/api/auth` | register, login, forgot-password, reset-password |
| Tourists | `/api/tourists` | create, list, get, update, delete |
| GPS | `/api/gps` | update, mobile-update, current, history, status |
| Zones | `/api/zones` | CRUD, check, recalculate-all |
| Dashboard | `/api/dashboard` | stats, tourists-live, risk-level, outside-safe-zone |
| Alerts | `/api/alerts` | capabilities, device/register, send |
| Incidents | `/api/incidents` | list, summary, create, update |
| Response units | `/api/response-units` | CRUD |

Example mobile location update:

```json
POST /api/gps/mobile-update
{
  "touristId": "tourist_mongo_id",
  "latitude": 15.335,
  "longitude": 76.46,
  "accuracy": 8,
  "batteryLevel": 78,
  "source": "android-app"
}
```

The mobile app should talk to these APIs and **never connect directly to MongoDB**.

## 🔐 Known Limitations

This is a prototype for learning and demo use. Before real use, improve these points:

- API routes are not protected. The JWT middleware exists but is not applied to routes.
- The frontend does not send the token with API requests.
- Password-reset tokens are stored as plain text.
- The frontend API URL is hard-coded to `http://localhost:5000/api`.
- The monitoring page polls the backend every second (no WebSockets).
- Push notifications are a placeholder. Firebase Cloud Messaging is not integrated.
- There are no automated tests.

## 🗺 Roadmap

- [ ] Apply JWT authorization to all protected API routes
- [ ] Firebase Cloud Messaging for Android push alerts
- [ ] Draw and edit zone polygons directly on the map
- [ ] Tourist mobile app with secure authentication
- [ ] Alert history and acknowledgment tracking
- [ ] WebSockets for real-time updates

## 👤 Author


GitHub: [dharavatsaibharath](https://github.com/dharavatsaibharath)

