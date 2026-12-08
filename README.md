# Smart Student Assistant

A study planner for university students that runs on the web, Android and iOS.
Take a photo of your timetable (or upload the PDF) and the app turns it into a weekly
schedule, then keeps track of exams, homework and reminders for you.

Built by **Ahmed Mutaz** and **Mücahid Abdüllatif**.

## Features

### Timetable import with Gemini
- Upload a PNG, JPG or PDF of your school's timetable. Gemini's vision model reads it and
  extracts each course's title, teacher, room, day and hours.
- Many universities publish one big table for every year of a department
  (for example *Computer Engineering 1, 2, 3, 4*). The app detects these groups and shows
  a filter, so you can pick your own year and import only your courses.
- Search the parsed courses, select the ones you want, and add them to your week in one step.
- While the model is working, a progress indicator shows what it is currently doing.
- The model answers in the app's current language (Turkish or English).

### Focus timer
- Set the session length with a slider or type the minutes directly.
- Quick buttons for +5, +10, −5 and −10 minutes.
- Works in the browser and in the mobile apps.

### Reminders
- In the browser the app uses standard web notifications.
- On Android and iOS it uses native notifications through Capacitor, so reminders
  arrive even when the app is in the background.

## How it works

- **Frontend:** React 19, TypeScript and Tailwind CSS, built with Vite.
- **Backend:** a small Express server (`server.ts`) that serves the app and exposes
  `POST /api/parse-timetable`.
- **AI:** the `@google/genai` SDK calls Gemini from the server.
- **Data and auth:** Firebase Authentication (email/password and Google) and Cloud Firestore.
- **Mobile:** Capacitor wraps the web build into Android and iOS apps.

The Gemini API key never reaches the browser or the phone. It lives only in the server's
`GEMINI_API_KEY` environment variable, and the client talks to the server instead of calling
Gemini directly. The timetable endpoint keeps no state between requests, so the server can be
scaled out by running more instances.

## Running it locally

You need Node.js.

```bash
npm install
cp .env.example .env      # then set GEMINI_API_KEY
npm run dev               # starts the Express server with the app
```

To build and run the production version:

```bash
npm run build
npm start
```

## Firebase setup

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Add a **Web** app and copy its `firebaseConfig` values into `firebase-applet-config.json`.
3. Under **Authentication**, enable the **Email/Password** and **Google** providers.
4. Create a **Cloud Firestore** database.
5. Apply security rules so each user can only read and write their own data:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

The same rules are in [`firestore.rules`](firestore.rules).

## Building the mobile apps

Build the web app first with `npm run build`. Then:

**Android** (needs Android Studio and the Android SDK)

```bash
npm run cap:add-android    # first time only
npm run cap:sync           # copy the latest web build into the Android project
npm run cap:open-android   # open the project in Android Studio
```

In Android Studio, use **Build → Build Bundle(s) / APK(s) → Build APK(s)** for a debug APK,
or **Build → Generate Signed Bundle / APK** for a signed release build.

**iOS** (needs a Mac with Xcode)

```bash
npm run cap:add-ios        # first time only
npm run cap:sync
npm run cap:open-ios       # open the project in Xcode
```

In Xcode, pick a simulator and press **Run**. To install on your own phone, choose your Apple
account under **Signing & Capabilities**. For a distributable build, select
**Any iOS Device (arm64)**, then **Product → Archive → Distribute App**.

### App icon

The icon is at `src/assets/logo.png`. The quickest way to generate every size for both
platforms is Capacitor Assets:

```bash
npm install -D @capacitor/assets
# copy the logo to assets/icon.png, then:
npx capacitor-assets generate
```
