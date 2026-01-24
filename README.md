# 📚 VocaBuilderAI - AI-Powered Vocabulary Builder

<div align="center">

![Platform](https://img.shields.io/badge/Platform-Flutter-blue)
![Version](https://img.shields.io/badge/Version-1.0.0-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

**Learn vocabulary smarter with AI assistance**

[Features](#-features) • [Getting Started](#-getting-started) • [Documentation](#-documentation) • [Screenshots](#-screenshots) • [Contributing](#-contributing)

![Home Screen](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/Home.png?raw=true)

</div>

---

## 🌟 Features

### 🤖 AI-Powered Learning
- **Auto-complete word details** - AI generates definitions, examples, synonyms, antonyms, and emojis
- **Smart suggestions** - Get contextual learning recommendations
- **Grammar assistance** - AI explains verb tenses and grammar patterns
- **Ask AI feature** - Get instant answers while reading

### 📺 Media-Based Learning
- **Learn from Subtitles** - Upload .srt or .vtt files from TV shows and movies
- **Learn from Books** - Read ePub files and extract vocabulary
- **Context learning** - See words used in real scenarios
- **Save media vocabulary** - All extracted words stored for practice

### 🎮 Interactive Practice Games
- **Synonyms Flashcards** - Match words with similar meanings
- **Antonyms Flashcards** - Learn opposite words
- **Tenses Game** - Master verb conjugations with AI feedback
- **Mark words** - Focus practice on difficult vocabulary
- **Track progress** - See your improvement over time

### 🎨 Visual Learning
- **Emoji associations** - Link words with visual symbols
- **Image generation** - AI creates relevant images
- **GIF search** - Animated images for better memory (GIPHY integration)
- **Custom organization** - Categories and tags

### 💾 Data Management
- **Backup & Restore** - Never lose your progress
- **Export/Import** - Transfer data between devices
- **Offline support** - Access your vocabulary anytime

---

## 🚀 Getting Started

### Prerequisites

- Flutter 3.38.6 or higher
- Dart 3.10.7 or higher
- Android SDK 36.1.0 (for Android)
- Visual Studio 2026 (for Windows)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/codomium/VocanuilderAi.git
   cd VocanuilderAi
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### First Time Setup

1. **Get API keys** (Free options available):
   - **Gemini AI**: [https://ai.google.dev](https://ai.google.dev)
   - **OpenRouter** (free models): [https://openrouter.ai](https://openrouter.ai)
   - **GIPHY** (optional): [https://developers.giphy.com](https://developers.giphy.com)

2. **Configure in app**:
   - Open Settings → AI Provider
   - Enter your API key
   - Test connection
   - Start learning!

---

## 📖 Documentation

### Quick Links

- **[Complete User Guide](USER_GUIDE.md)** - Comprehensive documentation
- **In-App Tutorial** - Interactive walkthrough (tap ? icon)
- **Settings Help** - Tooltips for each feature

### Key Documentation Sections

- [Getting Started](USER_GUIDE.md#getting-started)
- [AI Configuration](USER_GUIDE.md#initial-setup---ai-configuration)
- [Creating Words](USER_GUIDE.md#creating--managing-words)
- [Media Learning](USER_GUIDE.md#learning-from-media)
- [Practice Games](USER_GUIDE.md#practice-games)
- [Troubleshooting](USER_GUIDE.md#troubleshooting)

---

## 🎯 How to Use

### Quick Start Guide

1. **Setup AI Provider**
   - Settings → AI Configuration
   - Choose Gemini or OpenRouter
   - Enter API key

2. **Add Your First Word**
   - Home → "Add Word"
   - Type word + meaning
   - Let AI auto-complete details ✨
   - Save!

3. **Learn from Media**
   - Media Center → Subtitles or Books
   - Upload file
   - Read and tap words to save
   - Practice with games

4. **Practice Daily**
   - Mark difficult words (bookmark icon)
   - Games → Choose Synonyms/Antonyms/Tenses
   - 10 minutes daily = Big progress!

---

## 📱 Screenshots

<div align="center">

### Main Features

| Home Screen | Settings | Flashcards |
|-------------|----------|------------|
| ![Home](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/Home.png?raw=true) | ![Settings](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/Settings.png?raw=true) | ![Front Card](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/FrontFlashCard.png?raw=true) |

### Practice Games

| Synonyms Game | Antonyms Game | Flashcard Back |
|---------------|---------------|----------------|
| ![Synonyms](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/MarkedSynonymsGame.png?raw=true) | ![Antonyms](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/MarkedAntonymsGame.png?raw=true) | ![Back Card](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/BackFlashcards.png?raw=true) |

### Media Learning

| Subtitle Learning | ePub Books | Review & Questions |
|-------------------|------------|-------------------|
| ![Subtitles](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/SubtitleLearning.png?raw=true) | ![ePub](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/EpubBooksLearning.png?raw=true) | ![Review](https://github.com/codomium/VocanuilderAi/blob/main/screenshots/ReviewHilightsAndQuestion.png?raw=true) |

</div>

---

## 🛠️ Built With

- **[Flutter](https://flutter.dev/)** - UI Framework
- **[Dart](https://dart.dev/)** - Programming Language
- **[Hive](https://pub.dev/packages/hive)** - Local Database
- **[Provider](https://pub.dev/packages/provider)** - State Management
- **[GoRouter](https://pub.dev/packages/go_router)** - Navigation
- **[Google Gemini](https://ai.google.dev/)** - AI Integration
- **[OpenRouter](https://openrouter.ai/)** - Multi-model AI Access
- **[GIPHY API](https://developers.giphy.com/)** - GIF Search

---

## 🏗️ Architecture

```
lib/
├── core/
│   ├── constants/      # App constants
│   ├── theme/          # Dark/Light themes
│   └── utils/          # Utilities & services
├── features/
│   ├── home/           # Home page
│   ├── vocabulary/     # Word CRUD operations
│   ├── tutorial/       # Interactive tutorial
│   ├── media/          # Subtitle & book learning
│   ├── games/          # Practice games
│   └── settings/       # App configuration
└── main.dart           # App entry point
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Reporting Bugs

1. Check if the bug already exists in [Issues](https://github.com/codomium/VocanuilderAi/issues)
2. Create a new issue with:
   - Clear title
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots (if applicable)
   - Device/OS information

### Suggesting Features

1. Open a [Discussion](https://github.com/codomium/VocanuilderAi/discussions)
2. Describe the feature
3. Explain why it would be useful
4. Provide examples

### Pull Requests

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**codomium**

- GitHub: [@codomium](https://github.com/codomium)

---

## 🙏 Acknowledgments

- Thanks to the Flutter community
- Google Gemini team for free AI access
- OpenRouter for multi-model API access
- All contributors and testers

---

## 📞 Support

Need help? Here's how to get support:

- **User Guide**: [USER_GUIDE.md](USER_GUIDE.md)
- **In-App Tutorial**: Tap the ? icon on Home screen
- **GitHub Issues**: [Report bugs](https://github.com/codomium/VocanuilderAi/issues)
- **Discussions**: [Ask questions](https://github.com/codomium/VocanuilderAi/discussions)

---

## 🗺️ Roadmap

### Planned Features

- [ ] Cloud sync across devices
- [ ] Social features (share word lists)
- [ ] Spaced repetition algorithm
- [ ] Mobile notifications for practice reminders
- [ ] More language support
- [ ] Community word lists
- [ ] Advanced analytics dashboard

---

## ⭐ Star History

If you find this project useful, please give it a star! ⭐

---

<div align="center">

**Made with ❤️ and Flutter**

[Back to top](#-vocabuilderai---ai-powered-vocabulary-builder)

</div>
