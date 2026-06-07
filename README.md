# RainiTracker — GPS Location App

An Android app that tracks your real-time GPS position, sends coordinates to a PHP/MySQL backend, and displays them on an interactive OpenStreetMap.

Built by **rainisveryswag** (Yousra) as part of Mobile Android Programming coursework.

---

## Features

- Real-time GPS tracking with automatic location updates
- Sends coordinates to a backend server via HTTP POST (Volley)
- Interactive OpenStreetMap with custom markers for every saved position
- Runtime permission handling for location and device ID
- Data stored persistently in a MySQL database

---

## Tech Stack

| Technology | Role |
|---|---|
| Java | Android development |
| OSMDroid | OpenStreetMap rendering |
| Volley | HTTP networking |
| PHP + PDO | REST API backend |
| MySQL | Data persistence |
| XAMPP | Local server environment |

---

## Project Structure

```
RainiTracker/
├── app/src/main/
│   ├── java/com/example/mapapplication/
│   │   ├── MainActivity.java        # GPS tracking + data posting
│   │   └── GoogleMapActivity.java   # OSM map + marker display
│   ├── res/
│   │   ├── layout/
│   │   │   ├── activity_main.xml
│   │   │   └── activity_google_map.xml
│   │   ├── drawable/
│   │   │   └── marker.png
│   │   └── xml/
│   │       └── network_security_config.xml
│   └── AndroidManifest.xml
└── backend/
    ├── createPosition.php           # Save a GPS position
    └── getPosition.php              # Retrieve all saved positions
```

---

## Setup

### Requirements
- Android Studio
- XAMPP (Apache + MySQL)
- Android emulator or physical device (API 24+)

### 1. Clone the repo
```bash
git clone https://github.com/rainisveryswag/RainiTracker.git
```

### 2. Backend setup
1. Start XAMPP (Apache + MySQL)
2. Copy the `backend/` folder to `C:\xampp\htdocs\map_project\`
3. Create a database called `map_project` in phpMyAdmin
4. Run this SQL:

```sql
CREATE TABLE `positions` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `latitude` double NOT NULL,
  `longitude` double NOT NULL,
  `date` datetime NOT NULL,
  `imei` varchar(50) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### 3. Android app
1. Open the project in Android Studio
2. Sync Gradle
3. Run on an emulator or physical device

---

## Required Permissions

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
```

---

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/map_project/createPosition.php` | POST | Save a GPS position |
| `/map_project/getPosition.php` | POST | Fetch all saved positions |

---

## Author

**rainisveryswag** — Yousra

Mobile Android Programming course project
