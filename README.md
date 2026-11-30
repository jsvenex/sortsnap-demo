# SortSnap: Smart Recycle Assistant

SortSnap helps people recycle correctly: take a photo of an item, find out what it is and how to dispose of it, then find a place to take it. It was my final year project for a Bachelor of Computer Science (Hons.) in Software Engineering.

> **About this repository:** this is a demo copy for code review. API keys, Firebase settings, server addresses and user data have been removed or replaced with placeholders, and the admin web portal is not included. It will not run until you add your own settings.

## Features

- **Waste scanning:** classifies a photo with an image model, then gives disposal guidance
- **AI chatbot:** answers recycling questions in text
- **Recycling guide:** browse categories and items with disposal advice
- **Map:** find recycling points, view their details and report problems with a location
- **Pickup requests:** ask for recyclables to be collected
- **Learning:** articles, quizzes and flashcards
- **Account and support:** sign-in, profile, FAQ and feedback

## How it works

```text
Flutter app ──► Firebase Authentication and Cloud Firestore
     │
     └──► Node.js / Express API ──► Image classifier (Python, Flask, TensorFlow)
                     │
                     └────────────► ILMU AI (chat and guidance)
```

For a photo, the API sends the image to the classifier, then asks ILMU AI to turn the result into guidance. The API retries when the classifier server is slow to wake up.

## Image classifier

| Item | Detail |
| --- | --- |
| Model | EfficientNetV2 (TensorFlow / Keras) |
| Classes | battery, cardboard, glass, metal, paper, plastic, trash |
| Images | 8,219 |
| Validation accuracy | 89.17% |

This is accuracy on the validation split, not a separate test set or real-world use. The app can also flag a photo as possibly containing mixed items.

## Tech stack

- **Mobile:** Flutter, Dart, Google Maps
- **Backend:** Node.js, Express
- **AI:** Python, TensorFlow, EfficientNetV2, ILMU AI
- **Data and sign-in:** Cloud Firestore, Firebase Authentication

## Project structure

| Folder | Contents |
| --- | --- |
| `mobile_app/` | Flutter app |
| `backend/` | Express API for the chatbot and image scanning |
| `cnn/` | Training notebook, trained model and Flask prediction API |

## Running it with your own settings

1. **Classifier**
   ```bash
   cd cnn
   pip install -r requirements.txt
   python app.py
   ```
2. **API:** copy `backend/.env.example` to `backend/.env`, add your ILMU API key, then:
   ```bash
   cd backend
   npm install
   npm start
   ```
3. **Mobile app:** create your own Firebase project and run `flutterfire configure`, which replaces the placeholders in `lib/firebase_options.dart` and adds the Android Firebase file. Put your Google Maps key in `android/app/src/main/AndroidManifest.xml`. Then:
   ```bash
   cd mobile_app
   flutter pub get
   flutter run
   ```
   The default server addresses work with the Android emulator. To use other servers, pass `--dart-define=API_BASE_URL=...` and `--dart-define=CNN_HEALTH_URL=...`.

The app also needs its own Firestore data, which is not included.

## Possible improvements

- Sign-in checks and request limits on the AI servers
- Automated tests
- Accuracy results on a separate test set
