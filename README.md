# Magic 8 Ball

A fun and interactive Flutter application that simulates a classic Magic 8 Ball fortune teller. Ask the app any yes/no question and tap the ball to receive mystical answers!

## Features

- 🎱 Interactive Magic 8 Ball with 5 different ball designs
- 🔮 Random fortune generation with each tap
- 🎨 Beautiful blue-themed UI with Material Design
- 📱 Cross-platform support (iOS and Android)
- ⚡ Fast and responsive user interface

## Installation

### Prerequisites

- [Flutter SDK](https://flutter.dev/docs/get-started/install) (version 3.8.1 or higher)
- [Dart SDK](https://dart.dev/get-dart)
- Android Studio or VS Code for development
- iOS development tools (for iOS deployment)

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd magic8ball
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

## Usage

1. Launch the Magic 8 Ball app
2. Think of a yes/no question
3. Tap the Magic 8 Ball to receive your answer
4. The ball will display one of 5 different mystical responses
5. Tap again for a new answer!

## Project Structure

```
lib/
├── main.dart          # Main application entry point
images/
├── ball1.png          # Magic 8 Ball design 1
├── ball2.png          # Magic 8 Ball design 2
├── ball3.png          # Magic 8 Ball design 3
├── ball4.png          # Magic 8 Ball design 4
└── ball5.png          # Magic 8 Ball design 5
```

## How It Works

The app uses Flutter's state management to randomly select and display different Magic 8 Ball images when the user taps the screen. Each tap triggers:

1. Random number generation (1-5)
2. State update to change the displayed ball image
3. Smooth UI transition to show the new ball

## Dependencies

- `flutter`: Main Flutter framework
- `cupertino_icons`: iOS-style icons for Flutter apps

## Development

### Running Tests
```bash
flutter test
```

### Building for Production
```bash
# For Android APK
flutter build apk

# For iOS (on macOS)
flutter build ios
```



## Acknowledgments

- Built with [Flutter](https://flutter.dev/)
- Magic 8 Ball concept inspired by the classic toy
- Part of the Udemy Flutter learning course
