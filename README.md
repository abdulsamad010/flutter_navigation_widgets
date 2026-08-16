# Flutter Navigation & Reusable Widgets

A Flutter application developed as **Week 2** of the **NextGenatix App Development Internship**.

This project focuses on Flutter navigation, reusable custom widgets, organized project structure, Material 3 design, ListView, ProductCard, and Bottom Navigation.

## Features

- Splash Screen with automatic navigation
- Login Screen with form validation
- Sign Up Screen with form validation
- Home Screen with product listing
- Reusable Custom Button
- Reusable Input Field
- Reusable Product Card
- Dummy product data
- ListView for displaying products
- Bottom Navigation Bar
- Separate About App screen
- Developer information
- Logout functionality with confirmation dialog
- Material 3 design
- Centralized application theme
- Responsive layout
- Organized project structure

## Screens

### Splash Screen

Displays the application branding and automatically navigates to the Login screen after a short delay.

### Login Screen

Allows users to enter their email and password with form validation and navigate to the Home screen.

### Sign Up Screen

Provides name, email, and password fields with validation and navigation back to Login.

### Home Screen

Displays dummy products using reusable `ProductCard` widgets inside a `ListView`.

The Home screen also includes:

- Bottom Navigation Bar
- About App navigation
- Logout functionality

### About App

Provides information about the application and developer, including professional and social profiles.

## Reusable Widgets

### Custom Button

A reusable button component that accepts button text and an `onPressed` callback.

```dart
CustomButton(
  text: "Login",
  onPressed: login,
)
```

### Input Field

A reusable form field supporting:

- Text editing controller
- Label
- Hint
- Icon
- Password fields
- Keyboard type
- Form validation

Example:

```dart
InputField(
  controller: emailController,
  label: "Email",
  hint: "Enter your email",
  icon: Icons.email_outlined,
  keyboardType: TextInputType.emailAddress,
  validator: emailValidator,
)
```

### Product Card

A reusable product card that displays:

- Product image
- Product name
- Product price

Example:

```dart
ProductCard(
  name: products[index]["name"],
  price: products[index]["price"],
  image: products[index]["image"],
)
```

## Navigation

The application demonstrates navigation between multiple screens using Flutter's `Navigator`.

```text
Splash
   ↓
Login
   ├──→ Sign Up
   └──→ Home
          ├──→ About App
          └──→ Logout → Login
```

## Bottom Navigation

The Home section includes a Material 3 Navigation Bar with two options:

- Home
- About

## Dummy Data

Product information is stored separately in:

```text
lib/data/dummy_data.dart
```

This keeps product data separate from the UI components.

The data is displayed through:

```text
dummy_data.dart
       ↓
ListView.builder
       ↓
ProductCard
```

## Project Structure

```text
lib/
│
├── data/
│   └── dummy_data.dart
│
├── screens/
│   ├── splash.dart
│   ├── login.dart
│   ├── signup.dart
│   ├── home.dart
│   └── about.dart
│
├── widgets/
│   ├── input_field.dart
│   ├── custom_button.dart
│   └── product_card.dart
│
└── main.dart

assets/
└── images/
```

## Technology Stack

- **Flutter**
- **Dart**
- **Material 3**

## Flutter Concepts Demonstrated

- `StatelessWidget`
- `StatefulWidget`
- `MaterialApp`
- Material 3 theming
- `ThemeData`
- `ColorScheme.fromSeed`
- `Navigator`
- `MaterialPageRoute`
- `Navigator.push`
- `Navigator.pushReplacement`
- `Navigator.pushAndRemoveUntil`
- `Form`
- `GlobalKey<FormState>`
- `TextEditingController`
- Form validation
- Custom reusable widgets
- `ListView.builder`
- `NavigationBar`
- `NavigationDestination`
- Responsive layout
- Asset management
- Organized project structure

## Design

The application uses **Material 3** with a centralized theme defined in `main.dart`.

The centralized theme controls:

- Application color scheme
- AppBar styling
- Card appearance
- TextField styling
- Button styling
- Navigation Bar styling
- Typography

Individual screens use the centralized theme while applying appropriate text hierarchy for headings, subtitles, labels, and supporting content.

## Getting Started

### Prerequisites

Make sure you have:

- Flutter SDK installed
- Dart SDK
- Android Studio or Visual Studio Code
- An Android emulator, physical device, or supported web/desktop environment

### Installation

Clone the repository:

```bash
git clone https://github.com/abdulsamad010/flutter_navigation_widgets.git
```

Navigate to the project directory:

```bash
cd flutter_navigation_widgets
```

Install dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

## Learning Outcomes

Through this project, I practiced:

- Building multi-screen Flutter applications
- Implementing screen navigation
- Creating reusable custom widgets
- Designing reusable form fields
- Creating reusable product cards
- Managing dummy application data separately from UI
- Using ListView for dynamic content
- Implementing Material 3 Navigation Bar
- Organizing Flutter projects into logical folders
- Centralizing application styling and theming
- Implementing form validation
- Managing navigation stacks during logout

## Internship

**NextGenatix App Development Internship**

**Week 2 — Navigation & Reusable Widgets**

### Objective

Learn navigation and reusable widgets while improving Flutter project organization and UI development practices.

### Topics Covered

- Navigator
- Routes
- Custom Widgets
- ListView
- GridView
- Bottom Navigation Bar
- Material 3
- Project Organization

## Developer

**Abdul Samad**

Flutter Developer | AI & Machine Learning

- GitHub: https://github.com/abdulsamad010
- LinkedIn: https://www.linkedin.com/in/abdulsamad010/
- YouTube: https://www.youtube.com/@abdulsamad010
- Email: abdulsamadabbasi010@gmail.com

## License

This project is licensed under the MIT License.

See the `LICENSE` file for more information.

---

**Built with Flutter & Dart**

**NextGenatix App Development Internship — Week 2**