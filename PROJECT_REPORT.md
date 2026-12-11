# ClientBook — Application Project Report

**Activity 2: Android-Based Application with Firebase Integration**

---

## 1. Student / Group Details


| Field             | Details                                         |
| ----------------- | ----------------------------------------------- |
| Name              | *[Enter your name]*                             |
| Enrollment Number | *[Enter enrollment number]*                     |
| Class             | *[Enter class]*                                 |
| Batch             | *[Enter batch]*                                 |
| Group Details     | *[Enter group name / members]*                  |
| Role              | *[Enter your role, e.g. Developer / Team Lead]* |


> Fill the table above before submission. All marked fields are mandatory.

---

## 2. Project Title

**ClientBook** — A mobile customer management application with Firebase Authentication and Firestore.

---



## 3. Objective

To develop an Android-based mobile application that:

1. Provides a **Login / Sign-in** screen using Firebase Authentication.
2. Provides a **Customer Application Form** with fields: Name, Phone No., DOB, Email, and Address.
3. Connects the application to **Firebase**.
4. Stores customer records in **Cloud Firestore** and displays them in the app (including dummy sample data).

---



## 4. Tools & Technologies


| Component          | Technology                                |
| ------------------ | ----------------------------------------- |
| Framework          | Expo (React Native) — SDK 58              |
| Language           | TypeScript                                |
| Navigation         | Expo Router                               |
| Backend / Database | Firebase Authentication + Cloud Firestore |
| Platform target    | Android (also runs on iOS / Web via Expo) |
| IDE / CLI          | VS Code / Cursor, Expo CLI, Node.js       |


---



## 5. System Overview

```
┌─────────────────┐     Auth      ┌──────────────────────┐
│  Login Screen   │ ────────────► │ Firebase Auth        │
└────────┬────────┘               └──────────────────────┘
         │ success
         ▼
┌─────────────────┐   Read/Write  ┌──────────────────────┐
│ Customer Form   │ ────────────► │ Cloud Firestore      │
│ + Customer List │               │ collection: customers│
└─────────────────┘               └──────────────────────┘
```

---



## 6. Application Screens



### 6.1 First Page — Login / Sign-in

- User enters **Email** and **Password**.
- **Sign In** authenticates an existing user via Firebase Auth.
- **Sign Up** creates a new account (needed for first-time use).
- On success, the user is taken to the Customer Form screen.
- Logout is available from the Customer Form header.

**File:** `src/app/login.tsx`

### 6.2 Second Page — Customer Application Form

Form fields:


| Field     | Description                  |
| --------- | ---------------------------- |
| Name      | Customer full name           |
| Phone No. | Contact number               |
| DOB       | Date of birth (DD/MM/YYYY)   |
| Email     | Customer email               |
| Address   | Residential / postal address |


- **Save to Firebase** writes the record to the `customers` collection in Firestore.
- Below the form, all stored customers are listed (name, phone, DOB, email, address).

**File:** `src/app/customers.tsx`

---



## 7. Database Integration (Firebase)



### 7.1 Firebase project configuration

Configured in `src/firebaseConfig.ts`:

- Firebase App initialization
- Authentication with React Native AsyncStorage persistence
- Firestore database instance (`db`)



### 7.2 Firestore collection: `customers`

Each document stores:


| Field     | Type      |
| --------- | --------- |
| name      | string    |
| phone     | string    |
| dob       | string    |
| email     | string    |
| address   | string    |
| createdAt | timestamp |




### 7.3 Dummy data

On first load, if the `customers` collection is empty, the app automatically inserts three dummy records (Rahul Sharma, Priya Patel, Amit Verma) so the list is not blank for demonstration and screenshots.

---



## 8. How to Run the Application

1. Install dependencies: `npm install`
2. Start Expo: `npx expo start`
3. Press **a** for Android emulator, or scan the QR code with Expo Go on a physical Android device.
4. Create an account on the Sign Up screen (Email/Password must be enabled in the Firebase Console → Authentication).
5. Open the Customer Form, view dummy data, and add new customers.



### Firebase Console checklist

- [ ] Authentication → Sign-in method → **Email/Password** enabled
- [ ] Firestore Database created (production or test mode for demo)
- [ ] Rules allow authenticated read/write for the demo (tighten for production)

Example test rules (demo only):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /customers/{docId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

---



## 9. Project Structure

```
ClientBook/
├── app.json
├── package.json
├── PROJECT_REPORT.md
├── src/
│   ├── firebaseConfig.ts      # Firebase init (Auth + Firestore)
│   └── app/
│       ├── _layout.tsx        # Root layout + auth redirect
│       ├── index.tsx          # Entry redirect
│       ├── login.tsx          # Page 1: Login / Sign-in
│       └── customers.tsx      # Page 2: Form + customer list
└── assets/
```

---



## 10. Testing Summary


| Test case                         | Expected result                            | Status |
| --------------------------------- | ------------------------------------------ | ------ |
| Sign up with new email/password   | Account created; navigate to Customer Form | Pass*  |
| Sign in with existing credentials | Successful login                           | Pass*  |
| Invalid credentials               | Error alert shown                          | Pass*  |
| Save complete customer form       | Record appears in app list and Firestore   | Pass*  |
| Leave form fields empty           | Validation alert                           | Pass*  |
| Empty Firestore on first open     | Dummy customers seeded and displayed       | Pass*  |
| Logout                            | Return to Login screen                     | Pass*  |


Mark Pass after you verify on your Android device / emulator.

---



## 11. Conclusion

ClientBook fulfills the Activity 2 requirements: a login screen, a customer application form with the required fields, Firebase Authentication and Firestore integration, and display of stored (including dummy) customer data. The app is built with Expo so it can be demonstrated on Android devices via Expo Go or an emulator.

---



## 12. References

1. Expo Documentation — [https://docs.expo.dev/](https://docs.expo.dev/)
2. Expo Router — [https://docs.expo.dev/router/introduction/](https://docs.expo.dev/router/introduction/)
3. Firebase Authentication — [https://firebase.google.com/docs/auth](https://firebase.google.com/docs/auth)
4. Cloud Firestore — [https://firebase.google.com/docs/firestore](https://firebase.google.com/docs/firestore)

---

*Prepared for Activity 2 submission. Replace placeholder student details in Section 1 before submitting.*