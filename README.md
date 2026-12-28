# Navion: Smart Campus Navigation & Assistant

> Final Year Project, COMSATS University Islamabad · Spring 23

Navion is a mobile app for campus life. It gives students indoor and outdoor navigation with AR arrows, recognises campus buildings from a camera photo, and includes an AI campus assistant, emergency reporting, a moderated forum, societies, events and timetables.

## Watch the demo

[![Navion demo video](https://img.youtube.com/vi/HlZURnmcNWs/hqdefault.jpg)](https://youtu.be/HlZURnmcNWs)

## Try the app (Android)

1. Open the [**latest release**](https://github.com/War009/Navion_Official/releases/latest) on your phone, or scan the QR code.
2. Download `Navion.apk` and open it.
3. If asked, allow **Install unknown apps** for your browser.

<img src="images/qr.png" width="180" alt="QR code to download Navion">

*Android only. Some features need the campus environment and the Navion server to be online.*

## Features

- **Navigation:** outdoor routes and indoor maps, with standard and accessible routes and AR arrows that guide you.
- **Location recognition:** point the camera at a building and the app identifies it, using the camera and GPS together.
- **AI campus assistant:** ask questions by text or voice.
- **Emergency reporting:** report incidents with a photo and location, and receive campus alerts.
- **Forum:** discussion posts with AI content moderation and admin review.
- **Societies and events:** follow societies, see events, set reminders.
- **Timetable:** import classes and get reminders.
- **Admin tools:** manage reports, posts, societies and locations.

## Screenshots

| Home | Map & AR | Location recognition |
|---|---|---|
| <img src="images\Homescreen.jpeg" width="220"> | <img src="images\AR_Navigation.png" width="220"> | <img src="images\Location_Recognition.jpeg" width="220"> |

| AI assistant | Emergency | Forum |
|---|---|---|
| <img src="images\Campus_Assistant.jpeg" width="220"> | <img src="images\Emergency&Safety.jpeg" width="220"> | <img src="images\Forum_Feedscreen.png" width="220"> |

## How building recognition works

We collected 773 photos of 23 campus locations and trained a MobileNetV2 model with transfer learning. The model runs on the phone as TensorFlow Lite. In the app, GPS narrows the choice to nearby buildings, and the model picks among them. On photos held back from training, the model alone reached about 77% accuracy, and GPS filtering improves it further in our tests.

## How AR navigation works

1. **Route planning.** The app plans the route on the campus map. Outdoors it uses the campus walking-path network with a shortest-path search (Dijkstra). Indoors it uses a floor map of rooms and corridors with an A* search. You can choose a standard or an accessible route.
2. **Hand-off to AR.** The route's waypoints are passed from the Flutter app to the Unity AR view.
3. **Guidance on the camera.** Unity, using AR Foundation and ARCore, draws 3D arrows and a path on the live camera view, so you follow the line to your destination.
4. **Live tracking.** The app keeps tracking your position. If you leave the route, it detects that and calculates a new one. It also detects when you arrive.
5. **Outdoor to indoor.** When you reach a building, the app switches from outdoor navigation to the indoor map.

## Tech stack

| Area | Technology |
|---|---|
| Mobile app | Flutter / Dart |
| AR | Unity 6 with AR Foundation / ARCore, embedded in Flutter |
| Backend & data | Firebase (Authentication, Realtime Database, Cloud Messaging, Storage) |
| Assistant server | Python Flask, calling the Gemini API |
| On-device AI | TensorFlow / Keras → TensorFlow Lite (MobileNetV2) |
| Maps & location | MapLibre, Google Maps, Geolocator |
| Voice | speech_to_text, flutter_tts |
| Timetable OCR | Google ML Kit text recognition |

## Team

- Warda Irfan · Developer
- Areej Iman · Developer

**Supervisor:** Ms. Gulmina Rextina

## Notes

- This is a university project. The source code is not published.
- The AI assistant needs the Navion server to be running. Shown in the video

© 2026 Navion team. All rights reserved.
