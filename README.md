# SmartBus TN - Advanced Bus Tracking & Booking

A professional Flutter application for bus tracking and booking in Tamil Nadu, featuring secure Firestore-based OTP authentication, voice assistance, and real-time tracking.

## 🚀 Key Features

### 🔐 Secure Authentication
*   **Firestore OTP System**: Manual verification system using your Firestore `users` collection.
*   **Persistent Session**: Stay logged in until you manually click logout.
*   **Two-Screen Verification**: Clean, professional UI for entering phone numbers and 6-digit OTPs in discrete boxes.

### 🚌 Booking & Management
*   **Journey Search**: Find buses between districts in Tamil Nadu.
*   **Booking History**: View all your confirmed and cancelled tickets.
*   **Ticket Cancellation**: One-tap cancellation with automated refund notifications.
*   **Status Indicators**: Green "CONFIRMED" and Red "CANCELLED" tags for clear history management.

### 📍 Live Tracking
*   **Real-time Status**: Track the location, speed, and distance of your bus directly from your history.
*   **Arrival Estimation**: Get dynamic ETA updates as the bus moves.

### 🎙️ Voice Assistant
*   **Hands-free Navigation**: Control the app using voice commands:
    *   "Open live chat"
    *   "Open contact / Call us"
    *   "Track my bus / Open live status"
    *   "Show my tickets"
    *   "Logout"
*   **Voice Booking**: Assistance for booking tickets using natural speech.

---

## 🛠️ Backend Configuration (Firestore)

To allow users to log in, you must add them manually to your Firebase Console:

1.  **Collection Name**: `users`
2.  **Document Fields**:
    *   `phone` (String): e.g., "9688561532"
    *   `otp` (String): e.g., "890232"
    *   `name` (String): e.g., "Aldan"

### Firestore Security Rules
Ensure your rules allow reading for the login check:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

---

## 💻 Development Setup

### Dependencies
*   `firebase_core`: ^3.8.0
*   `firebase_auth`: ^5.7.0
*   `cloud_firestore`: ^5.5.0
*   `flutter_tts`: ^4.2.2
*   `speech_to_text`: ^7.0.0
*   `provider`: ^6.1.1

### Installation
1.  Enable **Developer Mode** in Windows Settings.
2.  Run `flutter clean`
3.  Run `flutter pub get`
4.  Run `flutter run -d chrome` (for Web) or `flutter run` (for Android)

---

## 📱 User Interface Highlights
*   **Modern Dashboard**: Redesigned home screen with a red "Voice Booking Assistance" button at the top.
*   **Smart Navigation**: Restricted "Back" button on the dashboard to ensure session security—logout is the only way to exit.
*   **E-Tickets**: High-quality QR code tickets including specific seat numbers and travel details.

---

© 2024 SmartBus TN Development Team
