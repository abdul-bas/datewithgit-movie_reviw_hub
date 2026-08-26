# 🎬 MovieReviewHub

<p align="center">
  <img src="assets/Screenshot_2024-12-28_142342-removebg-preview.png" width="180" alt="MovieReviewHub Logo">
</p>



---

## 📱 About the Project

**MovieReviewHub** is a Flutter-based movie review application designed to help users discover the latest movies and make better decisions before watching a movie.

The application is managed by an **Admin**, who can manage movie-related content.

Users can explore the latest movies, watch trailers, view ratings, read reviews, add their own ratings, and express their opinions through the comment section.

After exploring the movie information, users can decide whether they want to watch the movie and purchase a ticket.

---

##  Features

###  User Features

-  Explore the latest movies
-  Search for movies
-  Browse movies by categories
-  Browse movies by genres
-  Watch movie trailers
-  View movie ratings
-  Add your own rating
-  Read movie reviews
-  Express opinions through comments
-  Add movies to wishlist
-  Manage user account
-  Manage application settings

###  Admin Features

-  Manage movies
-  Manage movie categories
-  Manage movie genres
-  Add and update movie information
-  Add and manage movie images
-  Add movie trailers
-  Delete movie content
-  Manage content through the control panel

---

##  Technologies Used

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

##  Project Structure

```text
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