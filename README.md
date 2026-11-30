<h1 align="center">EgyGuests · Home Services Platform</h1>
<p align="center"><b>Two Flutter apps: one for customers, one for service providers</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/LiveKit-calls-1F1F1F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.egyguests.customer"><b>📲 Customer app on Google Play</b></a> ·
  <a href="https://play.google.com/store/apps/details?id=com.egyguests.provider"><b>📲 Provider app on Google Play</b></a>
</p>

> 🔒 **Showcase only.** The source code is private. This page describes what I built.

## About

EgyGuests connects guests and home owners in Egypt with freelancers and merchants who provide home and hospitality services. Customers request a service and follow it live. Providers receive the jobs, do the work and get paid.

**My role:** Mobile engineer (part-time, remote, 2025 – present). I develop both Flutter apps and keep adding features.

## Customer app

- **Sign-in:** WhatsApp OTP, Google and Apple sign-in, plus a guest mode
- **Service request flow:** a step-by-step funnel to describe the job, add photos or videos, and set the address
- **Maps and location:** pick and confirm the address on a map
- **Live order tracking** with real-time updates (Socket.IO)
- **In-app chat, plus voice and video calls** (LiveKit, with native incoming-call screens)
- **Payments** through Moyasar
- **Media:** camera, image cropping, and video and image compression before upload
- **QR scanning**, deep links and share
- **Push notifications** and an app badge (Firebase)
- **Arabic and English**

## Provider app

- **Onboarding with identity check:** photo verification with face detection (Google ML Kit)
- **Job inbox:** receive jobs and update their status in real time
- **Proof of work:** photos, videos and voice notes
- **Location and maps** for job addresses
- **Calls with customers** (LiveKit and CallKit)
- **QR codes**, offline/online detection and push notifications

## Tech stack

| Area | Tools |
|---|---|
| Framework | Flutter, Dart |
| Real-time | socket_io_client, LiveKit, flutter_callkit_incoming |
| Maps | flutter_map, latlong2, geolocator |
| Media | camera, image_picker, image_cropper, video_compress, record |
| Auth | OTP, google_sign_in, sign_in_with_apple, flutter_secure_storage |
| Payments | Moyasar |
| Firebase | Messaging, Crashlytics |
| Backend | REST API (NestJS) |

---

<p align="center">Built by <a href="https://github.com/senosigomaa">Senosi Gomaa</a> · <a href="https://senosigomaa.site/">Portfolio</a></p>
