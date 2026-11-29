# 🔐 Sign-In & Sign-Up Form

### A Responsive Authentication Interface Powered by Firebase

A responsive web-based authentication application built with HTML, CSS, JavaScript and Firebase Authentication. Users can create accounts, sign in, log out, and access a profile area where posts are retrieved from the WordPress REST API.

## 🌐 Live Demo

**Try the application here:**

[View Live Application](https://bisshy.github.io/webpage-signin-signup-form/)

## 📸 Screenshots

Here is a preview of the application's interface.

### Login Page

![Login Page](screenshots/login.png)

### Sign-Up Page

![Sign-Up Page](screenshots/signup.png)

### User Profile / Dashboard

![User Profile](screenshots/profile.png)

## ✨ Features

- **User Registration:** Create an account using email and password.
- **User Login:** Authenticate existing users with Firebase Authentication.
- **Form Switching:** Switch between login and registration forms without reloading the page.
- **Authentication State Management:** Automatically detect whether a user is signed in or signed out.
- **User Profile:** Display the authenticated user's email address.
- **Logout:** Sign out of the current session.
- **WordPress Integration:** Fetch and display published posts using the WordPress REST API.
- **Friendly Error Messages:** Display understandable authentication error messages.
- **Responsive Design:** Adapt the interface to mobile, tablet and desktop screens.

## 🛠️ Technologies Used

| Technology              | Purpose                             |
| ----------------------- | ----------------------------------- |
| HTML5                   | Application structure               |
| CSS3                    | Styling and responsive layout       |
| JavaScript (ES Modules) | Application logic and interactions  |
| Firebase Authentication | User registration and login         |
| WordPress REST API      | Retrieving and displaying posts     |
| Git & GitHub            | Version control and project hosting |

## 📁 Project Structure

```text
Signup-form/
│
├── screenshots/
│   ├── login.png
│   ├── signup.png
│   └── profile.png
│
├── index.html
├── styles.css
├── index.js
├── .vscode/
└── README.md
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Bisshy/webpage-signin-signup-form.git
```

### 2. Open the Project

```bash
cd webpage-signin-signup-form
```

Open the folder in Visual Studio Code.

### 3. Configure Firebase

- Create a project in the [Firebase Console](https://console.firebase.google.com/).
- Register a web application.
- Enable **Email/Password** under Authentication sign-in providers.
- Copy your Firebase web app configuration.
- Update the `firebaseConfig` object in `index.js` with your project's configuration.
- Configure the appropriate authorized domains in Firebase Authentication.

### 4. Run Locally

You can run the application using the VS Code **Live Server** extension.

1. Install Live Server in VS Code.
2. Right-click `index.html`.
3. Select **Open with Live Server**.

The application requires an internet connection to access Firebase and the WordPress REST API.

## 🔑 How It Works

1. A new user opens the registration form and enters their details.
2. Firebase Authentication creates their account using their email and password.
3. Existing users can switch to the login form and authenticate.
4. Firebase monitors the authentication state.
5. When a user is authenticated, the application displays their profile area.
6. The application retrieves WordPress posts and displays them.
7. Users can log out to return to the login screen.

## 🔗 API Integration

The application uses the WordPress REST API to retrieve published posts:

```text
https://public-api.wordpress.com/wp/v2/sites/oakinronbi-zdiym.wordpress.com/posts
```

Post titles and excerpts are displayed in the authenticated user's profile area.

## 🔒 Security Notes

- Authentication is handled by Firebase Authentication.
- Never commit private credentials, service-account keys or other privileged secrets.
- Configure Firebase Authentication and applicable security settings in the Firebase Console.
- Validate and safely render content received from external APIs.

## 👨‍💻 Author

**Bisshy**

GitHub: [@Bisshy](https://github.com/Bisshy)

## 📄 License

This project is available for educational and portfolio purposes. Add a license file if you intend to distribute it under a specific open-source license.

---

_Built with HTML, CSS, JavaScript and Firebase._
