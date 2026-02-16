# Blinkit UI Clone 🛍️

A high-quality Flutter application that meticulously replicates the user interface of the **Blinkit** grocery delivery app. This project serves as a showcase for building complex, modern mobile UIs using Flutter, featuring custom layouts, responsive design, and smooth navigation.

## 📱 Features

This clone includes the following key screens and features:

- **Splash Screen**: Animated entry point to the application.
- **Login/Authentication**: Clean and intuitive login interface (`loginscreen.dart`).
- **Home Dashboard**: A rich homepage featuring:
    - Search bar and location header.
    - Promotional banners and carousels.
    - Product grids and category shortcuts.
- **Category Browser**: Detailed category view for browsing products (`categoryscreen.dart`).
- **Print Store**: specialized UI for document printing services (`printscreen.dart`).
- **Shopping Cart**: Cart interface for reviewing selected items (`cartscreen.dart`).
- **Bottom Navigation**: Custom navigation bar for easy access to Home, Cart, Categories, and Profile (`bottomnavscreen.dart`).

## 🛠️ Tech Stack & Dependencies

- **Framework**: [Flutter](https://flutter.dev/)
- **Language**: [Dart](https://dart.dev/)
- **Icons**: [Cupertino Icons](https://pub.dev/packages/cupertino_icons)
- **Fonts**: **Poppins** (Regular & Bold) custom fonts integration.
- **Architecture**: Domain-Repository pattern (lightly implemented structure).

## 📂 Project Structure

The project follows a clean and organized directory structure:

```
lib/
├── domain/            # Domain layer (constants, colors, etc.)
├── repository/        # UI layer content
│   ├── screens/       # Application screens
│   │   ├── bottomnav/ # Bottom navigation logic
│   │   ├── cart/      # Cart screen
│   │   ├── category/  # Product categories
│   │   ├── home/      # Main home dashboard
│   │   ├── login/     # Authentication screen
│   │   ├── print/     # Print store screen
│   │   └── splash/    # App splash screen
│   └── widgets/       # Reusable UI components
└── main.dart          # Entry point
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) installed on your machine.
- An IDE (VS Code or Android Studio) with Flutter extensions.
- An Android Emulator or physical device connected.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/Blinkit-UI-master.git
    cd Blinkit-UI-master
    ```

2.  **Install dependencies:**
    ```bash
    flutter pub get
    ```

3.  **Run the application:**
    ```bash
    flutter run
    ```

## 📸 Screenshots

| Splash Screen | Login Screen | Home Screen |
|:---:|:---:|:---:|
| <!-- Add Splash image link here --> | <!-- Add Login image link here --> | <!-- Add Home image link here --> |

| Categories | Print Store | Cart |
|:---:|:---:|:---:|
| <!-- Add Category image link here --> | <!-- Add Print image link here --> | <!-- Add Cart image link here --> |

## 🤝 Contributing

Contributions are welcome! If you'd like to improve the UI or add new features:

1.  Fork the project.
2.  Create your feature branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

## 📄 License

This project is open-source and available under the MIT License.

