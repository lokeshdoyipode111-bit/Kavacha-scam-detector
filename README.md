# 🛡️ KavachAI — Scam, QR & UPI Link Detector

**Live App:** [lokeshdoyipode111-bit.github.io/Kavacha-scam-detector](https://github.io)

**KavachAI** is a zero-login, privacy-first, offline-capable web application built to protect Indian smartphone users from digital fraud, fake UPI payment requests, malicious `.apk` files, and "Digital Arrest" scams in under 1 second.

## ✨ Key Features
- **QR Code Screenshot Forensics:** Decodes uploaded UPI QR screenshots locally in the browser using `jsQR` to expose fake "Cashback/Refund" debit traps before opening payment apps.
- **UPI Intent Inspector (`upi://pay`):** Extracts hidden Payee VPAs (`pa=`), merchant names (`pn=`), and pre-filled amounts (`am=`).
- **Lexical URL & Malware Detection:** Flags disposable TLDs (`.xyz`, `.top`, `.site`), URL shorteners, Punycode (`xn--`) spoofing, and fake RTO/KYC `.apk` installers.
- **Multi-Language Support:** Instant UI & warning translation in **English**, **ಕನ್ನಡ (Kannada)**, and **हिंदी (Hindi)**.
- **100% Client-Side & PWA Ready:** Runs completely on the user's device with zero server data collection, installable on Android home screens, and includes one-tap **WhatsApp Family Alerts** + **1930 Cybercrime Helpline** dialing.

## 🛠️ Tech Stack
- **Frontend:** Vanilla HTML5, CSS3 (Responsive Dark UI), JavaScript (ES6+)
- **QR Decoding:** `jsQR` (Client-side Canvas ImageData processing)
- **Offline Storage:** PWA Web App Manifest + Service Worker + `localStorage`
