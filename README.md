# ClientBook

ClientBook is a mobile customer and credit (*udhaar*) tracker built for small shopkeepers in India using Expo (React Native), TypeScript, and Firebase.

## The Problem It Solves

Small shopkeepers often track customer credit (*udhaar*) in paper notebooks, which makes it easy to lose records, miscalculate balances, or forget who owes how much. ClientBook replaces paper ledgers with a simple, mobile-first digital khata where every credit given and payment received is synced in real time and tied securely to the shopkeeper's account.

## Features

- **Email & Password Authentication**: Sign in and sign up with friendly error messages, route protection, and persistent sessions via `AsyncStorage`.
- **Dashboard Overview**: Real-time summary of **Total Outstanding**, **Total Customers**, and **Birthdays in the Next 7 Days**.
- **Customer Management**: Add, edit, search (by name or phone), and delete customers (deleting a customer also removes all their transactions).
- **Credit & Payment Ledger**: Record *Give Credit* and *Receive Payment* entries with optional notes, positive-amount validation, and atomic balance updates using Firestore transactions (`runTransaction`).
- **Quick Contact**: One-tap **Call** and **WhatsApp** buttons on customer profiles.
- **Dev Demo Seeder**: Development-only **Load dummy data** button to populate 5 sample customers with transactions.

## Tech Stack

- **Framework**: Expo (~58.1.0) & React Native (0.88.1)
- **Navigation**: Expo Router (file-based routing in `src/app/`)
- **Language**: TypeScript
- **Backend & Auth**: Firebase JS SDK (modular v9+) — Authentication & Cloud Firestore
- **Persistence**: `@react-native-async-storage/async-storage`
- **Date Picker**: `@react-native-community/datetimepicker`
- **Icons**: `@expo/vector-icons` (`Ionicons`)

## Firestore Structure

```text
users/{uid}/customers/{customerId}
  - name: string
  - phone: string (10 digits)
  - dob: string (DD/MM/YYYY)
  - email: string
  - address: string
  - balance: number (amount the customer owes)
  - createdAt: timestamp

users/{uid}/customers/{customerId}/transactions/{txId}
  - type: "credit" | "payment"
  - amount: number
  - note: string
  - createdAt: timestamp
```

Security rules are defined in `firestore.rules` so signed-in users can only read and write documents under their own `users/{uid}` path.

## Setup Steps

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Configure Firebase**

   - Create a Firebase project and enable **Email/Password** under **Authentication → Sign-in method**.
   - Create a **Cloud Firestore** database and publish the rules from `firestore.rules`.
   - Update `firebaseConfig` in `src/firebaseConfig.ts` with your Firebase web app credentials.

3. **Start the development server**

   ```bash
   npx expo start
   ```

   Scan the QR code with **Expo Go** on Android to run the app.

## Screenshots

> Add screenshots of your running app here before submitting.

| Login | Customers & Dashboard | Customer Detail | Add / Edit Customer |
| :---: | :---: | :---: | :---: |
| *Screenshot placeholder* | *Screenshot placeholder* | *Screenshot placeholder* | *Screenshot placeholder* |
