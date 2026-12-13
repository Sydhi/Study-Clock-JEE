[study_clock_readme.md](https://github.com/user-attachments/files/36280360/study_clock_readme.md)
# ⏱️ Study Clock

A distraction-free, offline-capable study timer and progress tracker available for **Android** and **PC/Web**. Designed with a sleek glassmorphic interface, Study Clock is tailored for students—particularly those preparing for competitive exams like **JEE Main**, **JEE Advanced**, and **Class 12 Boards**.

## ✨ Features

### ⏲️ Dual Timing Modes

* **Stopwatch Mode:** Track open-ended study sessions with a minimalist focus interface that hides navigation and clutter while the clock is running. Automatically splits sessions across midnight so daily stats remain accurate.
* **Pomodoro Timer:** Customizable focus intervals, break durations, and session counts with automated audio/haptic alerts and screen wake-lock support.

### 📚 Exam & Syllabus Integration

* **Built-in JEE Syllabus Picker:** Pre-loaded with Class 11 and Class 12 chapters across **Physics**, **Chemistry**, and **Mathematics**, alongside support for custom topics and subjects.
* **Live Formula Flashcards:** Displays rotating, chapter-specific key formulas and concepts right below your timer while you study.
* **Exam Countdowns:** Pin your target exam (e.g., JEE Main, Boards) to the top banner with a live countdown of days remaining.

### 📊 Analytics & Session Management

* **Daily & Weekly Insights:** Track your daily study hours against a customizable daily goal, monitor your active study streak, and visualize subject distribution via a dynamic donut chart and 7-day bar graph.
* **Session Grouping:** Organize individual study logs into named groups, edit session durations/subjects, or undo accidental deletions.

### 🎨 Deep Customization & Offline Portability

* **Themes & Typography:** Switch between Auto, Light, Dark, and OLED Black themes, plus a signature **Nothing OS-inspired** dot-matrix mode.
* **Ambient Effects:** Choose from 8 timer ring animations (`Breathe`, `Ripple`, `Orbit`, `Liquid`, `Halo`, `Morph`, `Sparkle`, `Still`) and 10 particle backgrounds (`Glow`, `Aurora`, `Bubbles`, `Stars`, `Snow`, `Fireflies`, `Confetti`, `Rain`, `Dotgrid`, `Calm`).
* **Cross-Device Sync via Backup:** Includes JSON copy/paste backup and restore functionality so you can seamlessly transfer your study history between the Android app and PC port.

## 🚀 Download & Installation

Pre-built versions for both **Android** and **PC** are available on the repository's Releases page.

### 📱 Android App (APK)

1. Go to the **[Releases]([https://github.com/Sydhi/Study-Clock---JEE/releases/tag/App])** section of this repository.
2. Download the latest `Study-Clock.apk` file onto your Android device.
3. Open the downloaded file and allow installation from unknown sources if prompted.

### 💻 PC / Desktop Port (Standalone HTML)

1. Go to the **[Releases]([https://github.com/Sydhi/Study-Clock---JEE/releases/tag/App])** section and download the `Study Clock.html` file (or clone this repository).
2. Double-click `Study Clock.html` to launch it directly in any modern web browser (Chrome, Edge, Firefox, Safari)—no internet connection, server, or installation required.
3. *(Optional)* In Chrome or Edge, click the **Install** icon in the address bar to run it as a standalone desktop app.

## 🛠️ Tech Stack

* **HTML5 & Semantic Dialogs:** Native `<dialog>` elements for modals, bottom sheets, and onboarding flows.
* **Modern CSS:** CSS Custom Properties, `conic-gradient` progress rings, CSS animations, `color-mix()`, and `env(safe-area-inset-*)` for notched mobile displays.
* **Vanilla JavaScript (ES6+):** Zero external dependencies or frameworks. Utilizes the Web Audio API (for timer chimes), Screen Wake Lock API, Vibration API, and `localStorage`.

## 💾 Data & Privacy

All your study logs, custom subjects, exam dates, and visual preferences are stored **100% locally** on your device. Nothing is ever sent to an external server.

To back up or move your history between your Android phone and PC, navigate to the **Look** tab $\rightarrow$ **Backup**, copy the generated JSON string, and paste it into the restore box on your other device.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
