# 🎬 MovieReviewHub

<p align="center">
  <img src="assets/images/movie_review_hub_logo.png" width="180" alt="MovieReviewHub Logo">
</p>

<h3 align="center">Discover Movies • Watch Trailers • Read Reviews • Share Opinions</h3>

---

## 📱 About the Project

**MovieReviewHub** is a Flutter-based movie review application designed to help users discover the latest movies and make better decisions before watching them.

The application is managed by an **Admin**, who can manage movie-related content.

Users can:

-  Explore the latest movies
-  Watch movie trailers
-  View movie ratings
-  Add their own ratings
-  Read movie reviews
-  Express their opinions through the comment section
-  Add movies to their wishlist
-  Search for movies
-  Browse movies by genres and categories

After watching the trailer and checking the ratings and reviews, users can decide whether they want to watch the movie and purchase a ticket.

---

##  Features

###  User

- User authentication
- Browse latest movies
- Search movies
- Browse categories
- Browse genres
- View movie details
- Watch movie trailers
- View ratings
- Add ratings
- Read reviews
- Add comments
- Add movies to wishlist
- Manage account
- Application settings

###  Admin

- Admin control panel
- Add movies
- Update movie information
- Delete movies
- Manage movie categories
- Manage movie genres
- Add movie posters
- Add movie trailers
- Manage movie-related content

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
| **Auto Size Text** | Responsive text |