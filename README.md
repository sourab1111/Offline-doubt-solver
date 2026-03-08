# 🤖 Offline AI — Android App

A fully offline AI assistant built entirely on Android using Acode + Termux.

---

## 📱 Features
- 💬 Chat UI with message bubbles
- 🎤 Voice input (speech-to-text)
- 🕒 Chat history with sessions
- 📚 Categories browser (9 knowledge topics)
- 🔍 Image analysis with ML Kit (on-device)
- 📖 Knowledge base with 30+ detailed Q&A entries
- 100% offline — no internet required

---

## 🏗 Project Structure

```
OfflineAI/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/offlineai/app/
│       │   ├── activities/
│       │   │   ├── SplashActivity.java
│       │   │   ├── MainActivity.java
│       │   │   ├── ChatActivity.java
│       │   │   ├── HistoryActivity.java
│       │   │   ├── CategoriesActivity.java
│       │   │   └── ImageAnalysisActivity.java
│       │   ├── adapters/
│       │   │   ├── ChatAdapter.java
│       │   │   ├── HistoryAdapter.java
│       │   │   └── CategoryAdapter.java
│       │   ├── database/
│       │   │   └── DatabaseHelper.java
│       │   ├── engine/
│       │   │   └── SearchEngine.java
│       │   ├── models/
│       │   │   ├── ChatMessage.java
│       │   │   ├── KnowledgeEntry.java
│       │   │   ├── Category.java
│       │   │   └── HistorySession.java
│       │   └── utils/
│       │       └── ResponseFormatter.java
│       ├── assets/knowledge/
│       │   ├── science.json
│       │   ├── technology.json
│       │   ├── health.json
│       │   ├── business_history.json
│       │   └── general.json
│       └── res/
│           ├── layout/ (all XML layouts)
│           ├── drawable/ (bubbles, buttons)
│           └── values/ (colors, strings, themes)
├── build.gradle
├── settings.gradle
└── gradle.properties
```

---

 

