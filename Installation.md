# Installation Guide for Open-Mushaf Native

## Prerequisites
- Node.js (recommended latest LTS version)
- npm (comes with Node.js)
- Git
- Expo CLI

## Step-by-Step Installation

### 1. Clone the Repository
First, clone the Open-Mushaf Native repository to your local machine:

```bash
git clone https://github.com/adelpro/open-mushaf-native.git
```

### 2. Navigate to Project Directory
Change into the project directory:

```bash
cd open-mushaf-native
```

### 3. Install Dependencies
Install all required project dependencies:

```bash
npm install
```

### 4. Start the Development Server
Launch the Expo development server:

```bash
npx expo start
```
## Running on Different Platforms

### Android

Ensure you have Android Studio installed
Install the Expo Go app on your Android device
Scan the QR code displayed in the terminal with the Expo Go app

### Web

The Expo development server supports web deployment
Press w in the terminal to launch the web version
Open the provided localhost URL in your browser

### iOS

Requires a Mac with Xcode
Install the Expo Go app on your iOS device
Scan the QR code displayed in the terminal with the Expo Go app

## Troubleshooting

Ensure all dependencies are correctly installed
Check that you have the latest version of Node.js and npm
Verify your internet connection
If encountering issues, try:

```bash
npm cache clean --force
npm install
```
