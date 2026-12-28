# DrillEdu — Interactive School Safety & Drill Learning App

**DrillEdu** is a mobile-friendly web application built with **HTML5, CSS3, and JavaScript** that helps students and teachers learn, practice, and track essential school safety drills without needing Flutter or a heavy backend.

---

## Problem Statement

Many students only practice school safety drills once or twice a year. As a result, it is easy to forget important evacuation steps, emergency alarms, and protective actions during a real crisis. Traditional paper handouts are rarely engaging or easy to review on mobile devices.

## Proposed Solution

DrillEdu turns school safety training into bite-sized, interactive digital modules, a live readiness checklist, topic search, and self-paced multiple-choice quizzes with instant feedback and explanations—all accessible on phones, tablets, and laptops.

## Objective

To help students and educators stay calm, confident, and prepared for fires, earthquakes, evacuations, lockdowns, and everyday school emergencies through regular, offline-first digital practice.

## Features

- **Home Page & School Safety Intro**: Welcome message, safety overview, daily goal tracker, and Get Started call-to-action.
- **Responsive Navigation**: Slide-down drawer menu (`☰`) and scrollable bottom navigation linking **Home, Learn, Safety Topics, Quiz, Checklist, Progress, and About**.
- **5 Learning Modules**:
  - Introduction to School Safety Drills
  - Fire Safety Awareness
  - Earthquake Safety Awareness (*Drop, Cover, and Hold On*)
  - Emergency Evacuation
  - General Emergency Preparedness (with custom SVG illustration)
- **15-Question School Safety Quiz**: Multiple-choice questions covering fire safety, earthquake awareness, evacuation, and emergency preparedness with instant feedback, XP rewards, and a full **Quiz Results** answer review & retake button.
- **Interactive Safety Checklist**: Check off readiness items with live percentage progress, Mark All Done, and Reset controls.
- **Topic Search**: Live search across safety topics and learning modules.
- **Student Dashboard, Profile & Settings**: Dark mode toggle, notification preferences, display name customization, and logout flow.
- **Authentication & Contact Pages**: Login, Registration (with confirm password), and Contact forms with real-time validation and confirmation messages.
- **Offline-First Persistence**: All progress, XP, streaks, checklist items, and theme settings are saved locally using browser `localStorage`.
- **Responsive Design**: Optimized for small Android phones (`<= 400px`), tablets (`>= 600px`), and laptops (`>= 960px`).

## Technologies Used

- **HTML5** — Semantic, accessible page structure
- **CSS3** — Custom properties, light/dark themes, Flexbox, Grid, and media queries
- **JavaScript (ES6+)** — Quiz engine, live search, navigation, form validation, and `localStorage` persistence
- **SVG** — Crisp app logo and educational illustrations
- **Capacitor (Android)** — Wraps the HTML/CSS/JS app into a native Android APK (no Flutter)

## Project Structure

```text
Common-Template/Source-Code/
├── index.html              # Main single-page app entry point
├── html/
│   ├── login.html          # Login page with validation & show/hide password
│   ├── register.html       # Registration page with confirm password
│   ├── dashboard.html      # Student dashboard
│   ├── profile.html        # Student profile page
│   ├── settings.html       # Dark mode, notifications & logout
│   └── contact.html        # Contact form with confirmation
├── css/
│   └── style.css           # Shared theme & responsive styles
├── js/
│   ├── data.js             # Safety & practice quiz decks (incl. 15-Q Safety Quiz)
│   └── app.js              # Navigation, quiz engine, search, checklist, localStorage
├── images/
│   ├── logo.svg            # DrillEdu logo
│   └── preparedness.svg    # Emergency preparedness illustration
├── capacitor.config.json   # Capacitor configuration for Android
└── package.json            # Capacitor dependencies & scripts
```

## Installation & Running Locally

### Run in a Browser
1. Clone the repository:
   ```bash
   git clone https://github.com/daanya25bscit-ship-it/drilledu-01.git
   cd drilledu-01
   ```
2. Open `Common-Template/Source-Code/index.html` in any modern web browser.

### Build the Android APK (Capacitor + Gradle)
Prerequisites: **Node.js**, **Java 17+**, and **Android SDK (`ANDROID_HOME`)**.

```powershell
cd Common-Template/Source-Code
npm install
npx cap add android
npx cap copy android
cd android
.\gradlew assembleDebug
```

The generated debug APK will be located at:
```text
Common-Template/Source-Code/android/app/build/outputs/apk/debug/app-debug.apk
```
