# PRIMECHAT

A Telegram-inspired web messenger built with Firebase and GitHub Pages.

## Features

- **Firebase Authentication** — Email/password login & registration with username
- **User Directory** — Browse and search all registered users
- **One-to-One Chats** — Private 1:1 messaging with real-time sync
- **Real-time Messages** — Powered by Cloud Firestore with instant delivery
- **Typing Indicators** — See when the other person is typing
- **Online Status** — Green dot for active users
- **Responsive Layout** — Works on mobile and desktop (Telegram-style dark theme)
- **GitHub Pages Deployed** — Live at `https://231312qsar23sa.github.io/primechat/`

## Firebase Setup

This project uses the Firebase project **primechat-ecdca**. If you are forking or copying this project, you need to:

1. **Create a Firebase project** at [https://console.firebase.google.com](https://console.firebase.google.com)
2. **Enable Email/Password Authentication** in Firebase Auth
3. **Create a Web App** in Firebase project settings and copy the config
4. **Replace the `firebaseConfig`** object in `index.html` with your own config
5. **Set up Cloud Firestore** — Create a database in test mode (or with proper rules):
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
       match /chats/{chatId}/messages/{msgId} {
         allow read, write: if request.auth != null;
       }
       match /chats/{chatId} {
         allow read, write: if request.auth != null;
       }
       match /typing/{docId} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```
6. **Enable Google Fonts** (optional) and set up Cloud Storage rules if needed

## Firebase Configuration (Current)

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyBhh2a67tt7FAOxEHYum_a3Oj8kcFiJcSE",
  authDomain: "primechat-ecdca.firebaseapp.com",
  projectId: "primechat-ecdca",
  storageBucket: "primechat-ecdca.firebasestorage.app",
  messagingSenderId: "174935185951",
  appId: "1:174935185951:web:aeb7016992c1af4ef5532a"
};
```

> ⚠️ **Important:** The above config belongs to the `primechat-ecdca` Firebase project. If this project is deleted or the config is invalidated, users will see authentication and database errors. Replace with your own Firebase project config if needed.

## Architecture

| Component | Technology |
|-----------|-----------|
| Frontend | Vanilla HTML/CSS/JS (ES modules) |
| Auth | Firebase Authentication (Email/Password) |
| Database | Cloud Firestore |
| Hosting | GitHub Pages |
| CDN | gstatic.com (Firebase JS SDK) |

## Firestore Data Structure

```
users/{uid}
  uid: string
  username: string
  usernameLower: string
  email: string (optional)
  createdAt: timestamp
  lastSeen: timestamp
  isOnline: boolean

chats/{chatId}  (chatId = sorted uid pair)
  participants: [uid1, uid2]
  otherName: string
  lastMessage: string
  updatedAt: timestamp
  unread: { uid: count }

chats/{chatId}/messages/{autoId}
  senderId: string
  senderName: string
  text: string
  createdAt: timestamp
  readBy: [uid, ...]

typing/{chatId_userId}
  senderId: string
  senderName: string
  timestamp: timestamp
```

## Deployment

This repository is configured for **GitHub Pages** deployment.

1. Go to **Settings → Pages** in the repository
2. Set Source to **Deploy from a branch** → **main** → **/ (root)**
3. The site will be live at: `https://231312qsar23sa.github.io/primechat/`

## Setup Instructions for New Deployments

1. Fork this repository
2. Create a new Firebase project
3. Update `firebaseConfig` in `index.html` with your Firebase project config
4. Set up Firestore with the security rules above
5. Enable Email/Password auth in Firebase
6. Configure GitHub Pages (Settings → Pages)
7. Commit and push — the site will auto-deploy

## Browser Support

- Chrome, Firefox, Safari, Edge (latest versions)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

MIT
