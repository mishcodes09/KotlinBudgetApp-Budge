# Budge Budget Tracker App

This is a Kotlin-based Android app designed as part of the Prog3c course. It is a fully working prototype for a **budget tracking application** that allows users to manage their personal finances offline using Firebase. The app includes standard features outlined in the assignment brief as well as two original features we have implemented.

## 🔧 Features Implemented

### ✅ Core Requirements
- User registration and login with username and password stored in Firebase Authentication. 
- Add and manage expense entries (with category, description, date, start/end time).
- Optional photo attachment to expense entries.
- Create and manage categories for budget organization.
- View expenses over a user-defined time period.
- View total expenses per category.
- Set minimum and maximum monthly spending goals.
- Input validation and error handling to avoid crashes.

---

## 🌟 Custom Features 

### 1. **User-Specific Expense Filtering**
Each user only sees their own expenses once logged in. Expenses are associated with the user's account, ensuring privacy and personalized budget tracking.

> **Implementation**: 
> - Upon login, the app fetches the currently logged-in user's UID.
> - All expense data displayed is filtered using this UID.
> - Ensures data is separated per user.

### 2. **Dynamic Greetings and Personalized Dashboard**
After login, the user is greeted by name on the HomeFragment.

> **Implementation**:
> - User's name is retrieved from Firebase upon login.

---

## 📱 User Interface
- Built with intuitive navigation and clearly separated views for login, registration, adding expenses, and viewing summaries.
- Form validation with helpful error messages to guide the user.
- Responsive design with SeekBars and DatePickers for ease of use.

---

## 💾 Data Storage
- User accounts are stored in **Firebase Realtime Database**.

---

## 🛠️ Technologies Used
- Kotlin
- Android Studio
- Firebase Realtime Database (for authentication and user data)
- Git & GitHub for version control

---

## ✅ Testing and CI/CD
- Manual and automated testing on major features.
- Integrated with GitHub Actions to build the project automatically with every push.
- [Workflow used](https://github.com/IMAD5112/Github-actions/blob/main/.github/workflows/build.yml)

---

## 📦 APK Download
You can download the compiled APK from the `master` section of this repository.
