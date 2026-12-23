<p align="right">
  <strong>🇺🇸 English</strong> | <a href="./README.pt-br.md">🇧🇷 Ler em Português</a>
</p>

# IncluZone — Mobile App

> **Accessibility closer to everyone.**

[![Official Website](https://img.shields.io/badge/Official_Website-064579?style=for-the-badge&logo=vercel&logoColor=white)](https://incluzone.vercel.app/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/incluzone.tcc/)
[![Web Repository](https://img.shields.io/badge/Web_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mateusmenezesdev/incluzone-web)

**IncluZone** is a mobile application developed as a Capstone Project (TCC) for the Technical Course in Systems Development at **Etec** (Brazil). The platform combines crowdsourced mapping and artificial intelligence to locate, register, and monitor accessible parking spaces, promoting autonomy and safety in urban mobility.

---

## 📱 Demo

<p align="center">
  <img src="./docs/demo.webp" alt="IncluZone mobile app demonstration" width="300" />
</p>

---

## 🎯 Problem & Purpose

Finding available reserved parking spaces, dealing with misuse of these spots, and the lack of efficient monitoring create daily barriers for people who rely on urban accessibility. IncluZone centralizes this information in an interactive map covering spaces designated for:

- **PwD** (People with Disabilities)
- **Elderly people**
- **Pregnant women**
- **ASD** (Autism Spectrum Disorder)

---

## ✨ Key Features

- **Interactive Map with Filters:** Browse registered parking spaces via OpenStreetMap with category filters, displaying exact location, address, and site photo.
- **Smart Offline Mode:** Automatic Wi-Fi connectivity detection that loads cached map tiles offline whenever needed.
- **AI-Validated Spot Pre-Registration:** Users submit location, spot type, and a photo; **Google Gemini AI** analyzes the image to verify that the accessible parking spot actually exists before publishing it to the map.
- **Misuse Reporting:** Allows users to log and report irregular use of reserved spaces.
- **Authentication & History:** Secure Google OAuth login (powered by Supabase) and a history screen to view and manage submitted records.
- **Accessibility-First UI:** Built-in font size adjustment controls (increase/decrease), high contrast, clear iconography, and a streamlined side-menu navigation flow.

---

## 🛠️ Tech Stack

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

- **Mobile Front-end:** Flutter & Dart (Android-focused)
- **Back-end & Database:** Supabase (PostgreSQL) with Google OAuth authentication
- **Maps & Geolocation:** OpenStreetMap with offline cache support
- **Artificial Intelligence:** Google Gemini API for image validation

---

## 🌍 Social Impact & Legislation

This project aligns with the **UN 2030 Agenda** and Brazilian accessibility laws:

- **SDG 10 (Reduced Inequalities):** Promotes inclusion and autonomy for individuals facing mobility barriers.
- **SDG 11 (Sustainable Cities and Communities):** Contributes to more inclusive and accessible urban environments.
- **Brazilian Law No. 10,098/2000 & Decree No. 5,296/2004:** By mapping locations with accessible parking spaces, the app highlights compliance, encourages adherence to accessibility standards, and raises public awareness.

---

## 📁 Project Structure

```text
├── android/               # Native Android configuration
├── assets/                # Images, icons, and static resources
├── docs/                  # Project documentation and media
├── lib/                   # Main Dart/Flutter source code
├── analysis_options.yaml  # Lint rules and code quality settings
└── pubspec.yaml           # Dependencies and app metadata
```

---

## 🚀 Running Locally

1. Make sure you have the [Flutter SDK](https://docs.flutter.dev/get-started/install) installed.
2. Clone the repository:
   ```bash
   git clone [https://github.com/mateusmenezesdev/incluzone-app.git](https://github.com/mateusmenezesdev/incluzone-app.git)
   cd incluzone-app
   ```
3. Install dependencies:
   ```bash
   flutter pub get
   ```
4. Configure the required credentials (Supabase and Google Gemini API) and run the app:
   ```bash
   flutter run
   ```

---

## 🔗 Project Links

- 🌐 **Official website & APK download:** [incluzone.vercel.app](https://incluzone.vercel.app/)
- 💻 **Website repository:** [mateusmenezesdev/incluzone-web](https://github.com/mateusmenezesdev/incluzone-web)
- 📸 **Instagram:** [@incluzone.tcc](https://www.instagram.com/incluzone.tcc/)
