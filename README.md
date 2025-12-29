# Todo App

A Flutter-based todo application developed as a homework project for **Advanced Mobile Application Development** course.

## 📝 Description

This is a feature-rich todo management application that allows users to create, organize, and track their tasks with notifications and smart categorization.

## ✨ Features

- **Task Management**: Create, edit, and delete tasks
- **Smart Categorization**: View tasks by All, Today, and Upcoming
- **Date & Time Picker**: Set due dates and times for tasks
- **Local Notifications**: Get reminders 10 minutes before task due time
- **Undo Functionality**: Undo task completion within 5 seconds
- **Search**: Search tasks by title or description
- **Persistent Storage**: Tasks are saved locally on device
- **Clean Architecture**: Organized with domain, data, and UI layers

## 🛠️ Tech Stack

- **Framework**: Flutter 3.35.5
- **Language**: Dart 3.9.2
- **State Management**: Provider
- **Local Storage**: Path Provider
- **Notifications**: Flutter Local Notifications
- **UI Components**: Carousel Slider, Material Design

## 📋 Requirements

### Flutter & Dart
- **Flutter SDK**: 3.35.5 or higher
- **Dart SDK**: 3.9.2 or higher

### Android Development
- **Android SDK**: API Level 21 (Android 5.0) or higher
- **Gradle**: 8.x
- **Java**: JDK 11 or higher

### iOS Development (Optional)
- **Xcode**: 14.0 or higher
- **iOS**: 12.0 or higher

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone <repository-url>
cd todo_app
```

### 2. Install Dependencies
```bash
flutter pub get
```

### 3. Check Flutter Setup
```bash
flutter doctor
```
Ensure all required dependencies are installed and configured properly.

### 4. Run the Application

#### Using Flutter CLI
```bash
# Run on connected device or emulator
flutter run

# Run in release mode
flutter run --release

# Run on specific device
flutter devices              # List available devices
flutter run -d <device-id>   # Run on specific device
```

#### Using Dart CLI
```bash
# Note: Flutter apps are typically run with Flutter CLI
# But you can compile and run like this:
flutter build apk            # Build APK for Android
flutter build ios            # Build for iOS
```

### 5. Build for Production

#### Android APK
```bash
flutter build apk --release
```
Output: `build/app/outputs/flutter-apk/app-release.apk`

#### Android App Bundle
```bash
flutter build appbundle --release
```
Output: `build/app/outputs/bundle/release/app-release.aab`

#### iOS
```bash
flutter build ios --release
```

## 📁 Project Structure

```
lib/
├── config/              # Configuration files
│   ├── assets.dart
│   └── dependencies.dart
├── data/                # Data layer
│   ├── repositories/    # Repository implementations
│   └── services/        # Data services
├── domain/              # Domain layer
│   ├── entities/        # Business entities
│   ├── enums/          # Enumerations
│   └── usecases/       # Business logic use cases
├── ui/                  # Presentation layer
│   ├── home_page/      # Home screen
│   │   ├── components/ # UI components
│   │   └── viewmodels/ # View models
│   └── search_page/    # Search screen
└── main.dart           # Application entry point
```

## 📦 Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `provider` | ^6.1.5+1 | State management |
| `path_provider` | ^2.1.5 | Access device file system |
| `flutter_local_notifications` | ^19.5.0 | Local notifications |
| `timezone` | ^0.10.1 | Timezone handling |
| `intl` | ^0.20.2 | Internationalization and date formatting |
| `carousel_slider` | ^5.1.1 | Carousel UI component |

## 🎯 How to Use

1. **Create a Task**: Tap the floating action button (+) to create a new task
2. **Set Details**: Add title, description, due date, and time
3. **View Tasks**: Switch between All, Today, and Upcoming views using the carousel
4. **Complete Task**: Tap the checkbox to mark a task as complete (auto-deletes after 5 seconds)
5. **Undo**: Tap "Undo" in the snackbar to revert task completion
6. **Search**: Use the search functionality to find specific tasks

## 🔔 Notifications

The app schedules notifications 10 minutes before each task's due time. Make sure to grant notification permissions when prompted.

## 🐛 Troubleshooting

### Common Issues

**Issue**: Build fails with Gradle error
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

**Issue**: Notifications not working
- Ensure notification permissions are granted in device settings
- Check that the due time is at least 10 minutes in the future

**Issue**: Flutter not found
```bash
# Add Flutter to PATH
export PATH="$PATH:`pwd`/flutter/bin"
```

## 👨‍💻 Author

**Student**: ltt204  
**Course**: Advanced Mobile Application Development  
**Project**: Todo App - Homework Assignment

## 📄 License

This project is developed for educational purposes as part of a course assignment.

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- Course instructor and teaching assistants
- Open source community for the packages used

---

**Last Updated**: November 2025
# flutter_deploy_configuration
