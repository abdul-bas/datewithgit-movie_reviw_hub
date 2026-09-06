<div align="center">

<img src="assets/Screenshot_2024-12-28_142342-removebg-preview.png" width="160" alt="MovieReviewHub Logo">

# MovieReviewHub

**Discover, review, and decide what's worth watching.**

[![Status](https://img.shields.io/badge/status-active-brightgreen?style=flat-square)](#project-status)
[![Platform](https://img.shields.io/badge/platform-Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#technology-stack)
[![Language](https://img.shields.io/badge/language-Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#technology-stack)
[![Database](https://img.shields.io/badge/database-Hive-FFA500?style=flat-square)](#technology-stack)

</div>

---

## Table of Contents

- [Overview](#overview)
- [The Problem and the Solution](#the-problem-and-the-solution)
- [Product Capabilities](#product-capabilities)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Useful Commands](#useful-commands)
- [Project Status](#project-status)

---

## Overview

**MovieReviewHub** is a mobile-first movie review application built with **Flutter**, designed to solve a familiar problem: deciding what to watch, and whether it's worth watching, before committing the time.

The platform pairs an **admin-managed content catalog** — movies, categories, genres, images, and trailers — with a **user-facing discovery and review experience**. Users can browse the latest releases, filter by category or genre, watch trailers, read reviews, rate movies, and comment, all before deciding whether to book a ticket.

Admins maintain the source of truth for movie content. Users layer opinions, ratings, and discovery habits on top of it.

<div align="center">

**Admin curates the catalog. Users decide what's worth watching.**

</div>

---

## The Problem and the Solution

Picking a movie usually means jumping between trailers, ratings sites, and review threads scattered across different apps — a slow process with no single reliable source.

**MovieReviewHub consolidates that flow into one app:**

```
        Admin-Curated Movie Catalog
                    │
                    ▼
   Browsable Categories, Genres & Trailers
                    │
                    ▼
     Ratings, Reviews & Comments from Users
                    │
                    ▼
      Wishlist & Informed Watch Decisions
                    │
                    ▼
              Ticket Purchase
```

The admin side keeps content accurate and organized. The user side turns that content into a decision-making tool.

---

## Product Capabilities

| Area | What MovieReviewHub Delivers |
|---|---|
| 🔎 **Discovery** | Latest movies, search, category browsing, genre browsing |
| 🎬 **Movie Details** | Trailer playback, ratings display, review reading, cast/content info |
| 💬 **Engagement** | User-submitted ratings, comments, opinion sharing |
| ❤️ **Personalization** | Wishlist management, account management, app settings |
| 🛠️ **Content Administration** | Movie CRUD, category and genre management, image and trailer uploads, content deletion |
| 📋 **Control Panel** | Centralized admin dashboard for all content operations |

---

## Architecture

MovieReviewHub is organized around a **layered, feature-oriented structure** that separates core infrastructure, data models, and UI features.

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

### Project Structure

```
lib/
├── core/
│   ├── constants/
│   ├── database/
│   ├── theme/
│   └── utils/
├── model/
├── routes/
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
└── main.dart
```

| Folder | Responsibility |
|---|---|
| `account/` | User account & profile |
| `auth/` | Sign-in / sign-up flows |
| `categories/` | Category browsing |
| `common/` | Shared screen-level widgets |
| `control_panel/` | Admin content management |
| `drawer/` | App navigation drawer |
| `genre/` | Genre browsing |
| `home/` | Home feed & discovery |
| `log_out/` | Sign-out flow |
| `movie_details/` | Movie detail, trailer & reviews |
| `search_screen/` | Search |
| `settings/` | App settings |
| `splash_screen/` | Splash/launch screen |
| `wishlist/` | Wishlist management |

### Architectural Principles

- ⚙️ Core utilities, theming, and database access are isolated from feature UI.
- 🧩 Each feature lives under `ui/` as a self-contained module (auth, home, search, wishlist, control panel, etc.).
- 🗂️ Data models are centralized under `model/` and shared across features.
- 🧭 Navigation is centralized under `routes/` rather than scattered through widgets.
- 💾 Local persistence is handled through Hive, keeping the app fully functional offline for cached content.
- 🔐 Admin-only flows (`control_panel/`) are separated from general user-facing flows.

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

- ✅ Flutter SDK (stable channel)
- ✅ Dart SDK
- ✅ Android Studio or Xcode (for device/emulator builds)
- ✅ A connected device or emulator

### Installation

```bash
# 1. Clone the repository
git clone <repository-url>

# 2. Enter the project
cd MovieReviewHub

# 3. Install dependencies
flutter pub get

# 4. Generate Hive adapters
flutter pub run build_runner build --delete-conflicting-outputs

# 5. Run the app
flutter run
```

---

## Useful Commands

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

🟢 **Actively developed.** MovieReviewHub currently covers:

- ✅ Movie discovery (search, categories, genres)
- ✅ Trailer playback and movie details
- ✅ Ratings, reviews, and comments
- ✅ Wishlist and account management
- ✅ Admin control panel for full content administration
- ✅ Offline-capable local persistence via Hive

<div align="center">

Made with 🎬 for movie lovers everywhere

**Admin curates the catalog. Users decide what's worth watching.**

</div>

MovieReviewHub is an actively developed Flutter application implementing the full user and admin experience described above: movie discovery, ratings, reviews, wishlist, and a complete admin control panel for content management.

This project is open source and available under the MIT License.

> **Admin curates the catalog. Users decide what's worth watching.**
