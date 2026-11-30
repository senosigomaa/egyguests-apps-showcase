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

EgyGuests connects guests and home owners in Egypt with freelancers and merchants who provide home and hospitality services, such as pool care, cleaning, transport and hospitality. Customers book a service and follow it live. Providers receive the jobs, do the work and get paid.

**My role:** Mobile engineer (part-time, remote, 2025 – present). I develop both Flutter apps and keep adding features.

## Screenshots

<p align="center">
  <img src="screenshots/01-home.webp" width="180" alt="Home: choose a service" />
  <img src="screenshots/02-booking.webp" width="180" alt="Booking with clear prices" />
  <img src="screenshots/03-live-tracking.webp" width="180" alt="Live provider tracking" />
  <img src="screenshots/04-chat.webp" width="180" alt="Chat and call inside the order" />
  <img src="screenshots/05-profile.webp" width="180" alt="Profile, addresses and payment methods" />
</p>

## Customer app

- **Service catalog:** search services and filter by category (cleaning, transport, hospitality, pool care and more), with starting prices
- **Booking flow in 4 steps:** pick the service, the package and how often (once, weekly or every 2 weeks with discounts), with the full price shown before you confirm
- **Subscriptions:** cancel anytime or skip a visit up to 24 hours before
- **Live tracking:** see the provider on the map with the arrival time, and cancel the order if needed (Socket.IO)
- **Chat and calls inside each order:** quick replies, voice notes, attachments, plus voice and video calls (LiveKit, with native incoming-call screens)
- **Sign-in:** WhatsApp OTP, Google and Apple sign-in, plus a guest mode
- **Profile:** saved addresses, payment methods, language and currency settings, verified account status
- **Payments** through Moyasar
- **Media:** camera, image cropping, and video and image compression before upload
- **Push notifications**, deep links and an app badge (Firebase)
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
