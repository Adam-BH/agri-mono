# Agritopia

Agritopia is a smart agriculture platform that combines IoT, mobile, and web technologies to optimize water usage and improve farm productivity through real-time monitoring and intelligent control.

---

## Architecture

![Architecture Diagram](./Archi.jpg)

---

## Monorepo Structure

```
/agritopia
├── /agri-landing-website    # Landing website (Vite + React + Tailwind)
├── /iot                      # IoT firmware for sensors and controls
│   ├── Feeding_system_final.ino.ino
│   ├── Parameters_monitoring.ino
│   └── PV_rotation_final.ino
├── /mobileApp               # Mobile app (Expo + React Native)
│   ├── /app                 # App routes and screens
│   ├── /assets              # Images, icons, and ML models
│   ├── /components          # Reusable UI components
│   ├── /config              # Firebase configuration
│   ├── /contexts            # React contexts (Language, etc.)
│   ├── /data                # Type definitions
│   ├── /hooks               # Custom React hooks
│   └── /services            # API and auth services
└── /docs
```

---

## Tech Stack

### IoT

- **Microcontrollers**: ESP32
- **Sensors**: Soil moisture, temperature, and water flow sensors
- **Language**: Arduino (C++)

### Mobile App

- **Framework**: React Native (Expo)
- **Language**: TypeScript
- **Authentication**: Firebase Auth
- **Database**: Firebase Firestore / Realtime Database
- **UI**: Tailwind CSS

### Landing Website

- **Framework**: React + Vite
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Deployment**: Firebase Hosting

### Backend

- **Platform**: Firebase
- **Functions**: Firebase Cloud Functions
- **Authentication**: Firebase Auth

---

## Setup & Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/agritopia.git
cd agritopia
```

### IoT Firmware Setup

```bash
cd iot
# Flash the code to your ESP32 using Arduino IDE or PlatformIO
```

### Mobile App Setup

```bash
cd mobileApp
npm install
npx expo start
```

### Landing Website Setup

```bash
cd agri-landing-website
npm install  # or 'bun install'
npm run dev
```

---

## Environment Variables

Create a `.env` file in both the `mobileApp` and `agri-landing-website` folders:

```env
FIREBASE_API_KEY=your_key
FIREBASE_AUTH_DOMAIN=your_domain
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_bucket
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id
```

---

## Features

- ✅ Real-time sensor monitoring
- ✅ Smart irrigation and feeding system control
- ✅ PV (Photovoltaic) rotation control
- ✅ Remote control via mobile app
- ✅ Live web dashboard with responsive design
- ✅ Secure authentication with Firebase
- ✅ Multi-language support
- ✅ QR code scanning for device management
- ✅ Chatbot assistance
- ✅ Plant and fish species catalogue

---

## Project Structure Details

### Mobile App (`/mobileApp`)

- **(auth)**: Login and signup screens
- **(tabs)**: Home, catalogue, my garden, and settings
- **(settings)**: Profile and language settings
- **components**: Reusable UI components (buttons, cards, modals, etc.)
- **hooks**: Custom hooks for routing, IoT controls, QR scanning, etc.
- **services**: Firebase auth, catalogue, chatbot, and user services

### Landing Website (`/agri-landing-website`)

- **components**: Navigation, hero section, features, footer, etc.
- **pages**: Home and 404 pages
- **hooks**: Mobile detection utilities
- **lib**: Utility functions

### IoT (`/iot`)

- **Feeding_system_final.ino**: Automatic feeding system control
- **Parameters_monitoring.ino**: Real-time parameter monitoring
- **PV_rotation_final.ino**: Solar panel rotation control

---

## License

MIT License - See LICENSE file for details

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## Support

For support, contact the development team or open an issue on GitHub.
