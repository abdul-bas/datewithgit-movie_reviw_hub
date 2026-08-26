# MovieReviewHub

<p align="center">
  <img src="assets/Screenshot_2024-12-28_142342-removebg-preview.png" width="180" alt="MovieReviewHub Logo">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Project Status">
  <img src="https://img.shields.io/badge/platform-Flutter-02569B?logo=flutter&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/language-Dart-0175C2?logo=dart&logoColor=white" alt="Language">
  <img src="https://img.shields.io/badge/database-Hive-FFA500" alt="Database">
  <img src="https://img.shields.io/badge/license-private-lightgrey" alt="License">
  <img src="https://img.shields.io/github/last-commit/your-username/MovieReviewHub" alt="Last Commit">
</p>

<p align="center">
A Flutter-based movie discovery and review application that helps users decide what to watch — powered by an admin-curated content catalog and a community review layer.
</p>

---

## Overview

MovieReviewHub is a mobile-first movie review application built to solve a familiar problem: deciding what to watch, and whether it's worth watching, before committing the time.

The platform pairs an **admin-managed content catalog** — movies, categories, genres, images, and trailers — with a **user-facing discovery and review experience**. Users can browse the latest releases, filter by category or genre, then watch the trailer, read the reviews, check the ratings, and read the comment section to see what other users have expressed — and use all of that to decide whether or not to take the ticket.

Admins maintain the source of truth for movie content. Users layer opinions, ratings, and discovery habits on top of it.

> **Admin curates the catalog. Users decide what's worth watching.**

---

## The Problem and the Solution

Picking a movie usually means jumping between trailers, ratings sites, and review threads scattered across different apps — a slow process with no single reliable source.

MovieReviewHub consolidates that flow into one app:

```
Admin-curated movie catalog
            ↓
Browsable categories, genres, and trailers
            ↓
Watch the trailer
            ↓
Read the reviews
            ↓
Check the ratings
            ↓
Read the comment section (other users' opinions)
            ↓
Decide: take the ticket, or not
```

The admin side keeps content accurate and organized. The user side walks through trailer, reviews, ratings, and community comments to reach an informed go/no-go decision on the ticket.

---

## Product Capabilities

| Area | What MovieReviewHub delivers |
|---|---|
| **Discovery** | Latest movies, search, category browsing, genre browsing |
| **Movie details** | Trailer playback, ratings display, review reading, cast/content info |
| **Engagement** | User-submitted ratings, comments, opinion sharing |
| **Personalization** | Wishlist management, account management, app settings |
| **Content administration** | Movie CRUD, category and genre management, image and trailer uploads, content deletion |
| **Control panel** | Centralized admin dashboard for all content operations |

---

## Architecture

MovieReviewHub is a Flutter application organized around a layered, feature-oriented structure that separates core infrastructure, data models, and UI features.

```
Flutter App (Dart)
  ├── Core            Constants, local database, theming, utilities
  ├── Model           Data models shared across features
  ├── Routes          Navigation and route definitions
  └── UI              Feature modules (auth, home, search, control panel, etc.)
                  │
                  ▼
        Hive Local Database
  (movies, categories, genres, ratings, reviews, wishlist)
```

### Structure

```
lib/
│
├── core/
│   ├── constants/
│   ├── database/
│   ├── theme/
│   └── utils/
│
├── model/
│
├── routes/
│
├── ui/
│   ├── account/
│   ├── auth/
│   ├── categories/
│   ├── common/
│   ├── control_panel/
│   ├── drawer/
│   ├── genre/
│   ├── home/
│   ├── log_out/
│   ├── movie_details/
│   ├── search_screen/
│   ├── settings/
│   ├── splash_screen/
│   └── wishlist/
│
└── main.dart
```

### Architectural Principles

- Core utilities, theming, and database access are isolated from feature UI.
- Each feature lives under `ui/` as a self-contained module (auth, home, search, wishlist, control panel, etc.).
- Data models are centralized under `model/` and shared across features.
- Navigation is centralized under `routes/` rather than scattered through widgets.
- Local persistence is handled through Hive, keeping the app fully functional offline for cached content.
- Admin-only flows (`control_panel/`) are separated from general user-facing flows.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| **Flutter** | Cross-platform mobile application development |
| **Dart** | Application programming language |
| **Hive** | Local database and data persistence |
| **Hive Flutter** | Hive integration with Flutter |
| **Hive Generator** | Generate Hive adapters |
| **Build Runner** | Code generation |
| **YouTube Player Flutter** | Movie trailer playback |
| **Image Picker** | Image selection and management |
| **Path Provider** | Application file and directory access |
| **Carousel Slider** | Movie/content carousel |
| **Flutter Slidable** | Swipe actions |
| **Smooth Page Indicator** | Page navigation indicators |
| **Auto Size Text** | Responsive text sizing |
| **Cupertino Icons** | iOS-style icons |

---

## Getting Started

### Prerequisites

- Flutter SDK (stable channel)
- Dart SDK
- Android Studio or Xcode (for device/emulator builds)
- A connected device or emulator

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Enter the project
cd MovieReviewHub

# Install dependencies
flutter pub get

# Generate Hive adapters
flutter pub run build_runner build --delete-conflicting-outputs

# Run the app
flutter run
```

### Useful Commands

| Command | Purpose |
|---|---|
| `flutter pub get` | Install project dependencies |
| `flutter pub run build_runner build --delete-conflicting-outputs` | Generate Hive type adapters |
| `flutter run` | Run the app on a connected device/emulator |
| `flutter build apk` | Build a release Android APK |
| `flutter build ios` | Build a release iOS binary |
| `flutter analyze` | Static analysis and lint checks |
| `flutter test` | Run automated tests |

---

## Project Status

MovieReviewHub is an actively developed Flutter application implementing the full user and admin experience described above: movie discovery, ratings, reviews, wishlist, and a complete admin control panel for content management.

This is a private repository. All rights are reserved.

> **Admin curates the catalog. Users decide what's worth watching.**