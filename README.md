# Flag Quiz

Flutter flag quiz with SQLite-backed randomized questions and a results screen.

**Türkçe:** SQLite veritabanından rastgele bayrak soruları ve seçenekler getiren Flutter bilgi yarışması.

## Technology

Flutter · Dart · SQLite / sqflite

## What it demonstrates

- Build five-question rounds from stored flag records.
- Create multiple-choice answers using randomized incorrect options.
- Track correct and incorrect answers and show a success percentage.

## Getting started

Use a Flutter SDK whose bundled Dart version satisfies `>=3.3.1 <4.0.0` (see `pubspec.yaml`). Start an Android emulator or connect an Android device; the SQLite integration is intended for mobile use. 

```sh
flutter pub get
flutter run
```

Keep the asset folders in the repository; they are declared in `pubspec.yaml`.

## Code map

- [`lib/QuizScreen.dart`](<lib/QuizScreen.dart>): question and answer flow
- [`lib/flagsdao.dart`](<lib/flagsdao.dart>): randomized SQLite queries
- [`lib/ResultScreen.dart`](<lib/ResultScreen.dart>): round score
- [`lib/VeritabaniYardimcisi.dart`](<lib/VeritabaniYardimcisi.dart>): database initialization

## Current scope

Local quiz prototype without online rankings or user accounts.
