HealthMate – Personal Health Tracker App

A modern Flutter app to track your daily health habits — stay active, stay hydrated, stay healthy!

📱 About

HealthMate is a cross-platform mobile application built with Flutter that helps users monitor their daily health metrics including steps, calories, and water intake.
It uses SQLite for offline storage and follows Clean Architecture with Provider for state management.

✨ Features

✅ Track daily activities: steps, calories, water intake

📊 Dashboard showing today’s summary

📝 Full CRUD support (Create, Read, Update, Delete)

🔍 Search records by date

🎨 Modern Dark Blue Theme

💾 Offline storage with SQLite

📱 Follows Material Design 3

✏️ Form validation

🗑️ Swipe-to-delete with confirmation

🔄 Pull-to-refresh

🎯 Color-coded metrics

🟢 Steps (Green)

🟠 Calories (Orange)

🔵 Water (Blue)


Dashboard • Records List • Add / Edit Record

🏗️ Architecture Overview

The app follows Clean Architecture with a feature-based folder structure:

lib/
├── main.dart
├── core/
│   ├── database/
│   │   └── database_helper.dart
│   └── theme/
│       └── app_theme.dart
└── features/
    └── health_records/
        ├── models/
        │   └── health_record.dart
        ├── providers/
        │   └── health_record_provider.dart
        ├── screens/
        │   ├── dashboard_screen.dart
        │   ├── add_record_screen.dart
        │   └── records_list_screen.dart
        └── widgets/
            ├── summary_card.dart
            └── record_list_item.dart

🛠️ Tech Stack Overview
| Technology            | Purpose                           |
| --------------------- | --------------------------------- |
| **Flutter**           | Cross-platform mobile development |
| **SQLite (sqflite)**  | Local database storage            |
| **Provider**          | State management                  |
| **intl**              | Date formatting                   |
| **Material Design 3** | UI design system                  |



📦 Installation
Prerequisites

Flutter SDK 3.9.2+

Dart 3.9.2+

Android Studio / VS Code with Flutter plugins

Steps
# Clone the repository
git clone <repository-url>
cd healthmate

# Install dependencies
flutter pub get

# Run app
flutter run

# Build release APK
flutter build apk --release


# Build release APK
flutter build apk --release


APK output will be located at:

build/app/outputs/flutter-apk/app-release.apk

🚀 Usage Guide

➕ Add Record: Tap the floating action button

📄 View Records: Open the “Records” tab

🔍 Search by Date: Use the date picker

✏️ Edit Record: Tap any item

🗑️ Delete Record: Swipe left → confirm

🔄 Pull to Refresh the list

🗄️ Database Schema

Table: health_records

| Column   | Type         | Description       |
| -------- | ------------ | ----------------- |
| id       | INTEGER (PK) | Unique identifier |
| date     | TEXT         | Date (YYYY-MM-DD) |
| steps    | INTEGER      | Steps walked      |
| calories | INTEGER      | Calories burned   |
| water    | INTEGER      | Water intake (ml) |

🧪 Testing

Run all tests:

flutter test


Test coverage includes:

Model serialization & validation

CRUD operations

Date filtering

Form validation

🎨 Theme Colors
| Category     | Color | Hex       |
| ------------ | ----- | --------- |
| Primary Dark | 🔵    | `#0D47A1` |
| Primary Blue | 🔵    | `#1565C0` |
| Accent Blue  | 🔵    | `#42A5F5` |
| Steps        | 🟢    | `#4CAF50` |
| Calories     | 🟠    | `#FF6F00` |
| Water        | 🔵    | `#2196F3` |


👨‍💻 Development Tools
# Static analysis
flutter analyze

# Format code
flutter format lib/

📱 Supported Platforms

✅ Android

✅ iOS (Mac required for build)

⏳ Web (basic support)

⏳ Windows / Linux / macOS (experimental)

🤝 Contributing

Contributions are welcome!
Please open an Issue or submit a Pull Request.

📄 License

This project is licensed under the MIT License.

🙏 Acknowledgments

Flutter Team

Material Design

sqflite & Provider maintainers

Built with ❤️ using Flutter

