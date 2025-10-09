# NextFret

**Your Smart Guitar Learning Companion 🎸**

NextFret is a mobile app and backend system that helps guitarists learn songs, discover new music, and track their progress. It combines personalized song recommendations, chord visualization, and interactive practice tools.

---

## 🚀 Project Overview

* **Frontend:** React Native (Expo)
* **Backend:** Java Spring Boot
* **Database:** Simple local DB (with option to integrate SQL/PostgreSQL later)

---

## 🎵 Key Features

* **Song Search:** Find songs and view their chords.
* **Recommendations:** Personalized suggestions based on user profile - preferred genres and known chords.
* **User Library:** Save and organize favorite songs and chords.
* **Chord Display:** Learn chords directly within the app.
* **Metadata & Artwork:** Integrated iTunes API for covers and track info.
* **Playback Support:** Prepared for audio features via `expo-av`.
* **Data Parsing Engine:** Processed a massive dataset of tens of thousands of songs in multiple formats, building a custom **parser** that filtered and standardized them into a single clean format for analysis.

---

## 🧱 Structure

```
NextFret/
├── FRONT/NextFretApp/        # React Native app
│   ├── App.js
│   ├── components/
│   ├── contexts/
│   ├── navigation/
│   └── screens/
└── Backend/NextFretBackend/  # Java Spring backend
    ├── controller/
    ├── service/
    ├── entity/
    ├── db/
    └── util/
```

---

## ⚙️ Setup

### Backend

```bash
cd Backend/NextFretBackend
mvn clean package
java -jar target/nextfret-backend-1.0.0.jar
```

Server runs by default on **port 8080**.

### Frontend

```bash
cd FRONT/NextFretApp
npm install
npx expo start
```

Run on emulator or scan QR with Expo Go.

> Make sure the API base URL in the app matches your backend address.

---

## 📡 Example API Endpoints

| Action              | Method | Endpoint                         |
| ------------------- | ------ | -------------------------------- |
| Get recommendations | GET    | `/recommendations/user/{userId}` |
| Search songs        | GET    | `/recommendations/search?query=` |
| Get user profile    | GET    | `/users/{userId}/profile`        |

---

## 👥 Authors

* **@orelemu** – Mobile & backend development
* **@YuvalGreenberg** – Core architecture & backend logic
