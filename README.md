# Personal-data-sharing-tracker
# 🔐 DataTrack – Personal Data Sharing Tracker

A web-based **Personal Data Sharing Tracker** developed using HTML, CSS and JavaScript. DataTrack helps users manage and monitor the personal information they share with different organizations and services.

The application includes demo login and registration, a dashboard, data sharing management, browser notifications and Progressive Web App (PWA) features.

## 🌟 Features

### 1. User Authentication
- User registration with name, email and password.
- Demo login functionality.
- Password confirmation during registration.
- Logout functionality.
- Browser-based demo session management.

### 2. Dashboard
- Display total sharing records.
- Display active sharing records.
- Display revoked sharing records.
- Simple and user-friendly interface.

### 3. Data Sharing Management
- Add new data sharing records.
- View saved records.
- Search sharing records.
- Filter records by status.
- Update sharing status.
- Delete individual records.

### 4. CSV Export
- Export sharing records into CSV format.
- Download records for future reference.
- Open exported records using spreadsheet applications.

### 5. Browser Notifications
- Request browser notification permission.
- Display a test notification.
- Use browser notification functionality.

### 6. Progressive Web App (PWA)
- Installable web application.
- Web App Manifest.
- Service Worker integration.
- Offline application shell after initial caching.
- Online and offline status indicator.
- Local browser storage.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and layout |
| JavaScript | Application functionality |
| Local Storage | Browser-based data storage |
| Web Crypto API | Demo password hashing |
| Service Worker | Offline support |
| Web App Manifest | PWA configuration |
| Firebase Hosting | Website deployment |

## 📁 Project Structure

```text
DataTrack/
│
├── index.html
├── style.css
├── app.js
├── auth.js
├── manifest.json
├── service-worker.js
├── firebase.json
├── .firebaserc
├── README.md
│
└── icons/
    ├── icon-192.svg
    └── icon-512.svg
```

## 💻 Requirements

- Visual Studio Code
- Google Chrome or Microsoft Edge
- Live Server Extension
- Node.js and Firebase CLI (for Firebase deployment)

## 🚀 How to Run the Project

1. Download or clone this GitHub repository.
2. Open the project folder in Visual Studio Code.
3. Install the Live Server extension.
4. Open `index.html`.
5. Right-click and select **Open with Live Server**.
6. The application opens in your browser.

Example:

```text
http://127.0.0.1:5500
```

