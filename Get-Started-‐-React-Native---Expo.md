# Getting Started with the React Native + Expo

## Prerequisites

- Node.js v20.10.0
- npm or yarn package manager
- Expo CLI

## Installation

1. Navigate to the frontend directory:
```bash
cd react-frontend
```

2. Copy the environment variables template:
```bash
cp .env.example .env
```

3. Install dependencies:
```bash
npm install
```

## Running the Application

### Development Mode

To start the development server:
```bash
npx expo start -c
```

This will:
- Start the Expo development server
- Open the Expo Developer Tools in your browser
- Provide options to run the app on:
  - Web browser
  - iOS simulator (requires Xcode on macOS)
  - Android emulator (requires Android Studio)
  - Physical device via Expo Go app

### Building for Web

To build the web version:
```bash
npm run build
```

This will:
- Export the app for web deployment
- Generate service worker for PWA functionality
- Output the build to the `dist` directory

### Testing the Build

To serve the built web version locally:
```bash
npm run serve
```

## Project Structure

Key directories and files:

- `/app` - Main application screens and navigation
- `/components` - Reusable React components
- `/constants` - Application constants (colors, styles)
- `/assets` - Static assets (images, fonts)
- `/types` - TypeScript type definitions
- `/public` - Public assets for web deployment

## Available Scripts

- `npm start` - Start Expo development server
- `npm run android` - Run on Android
- `npm run ios` - Run on iOS
- `npm run web` - Run in web browser
- `npm run build` - Build for web deployment
- `npm run deploy` - Deploy to Netlify
- `npm run serve` - Serve built web version

## PWA Support

The application includes Progressive Web App (PWA) support with:
- Service Worker for offline functionality
- Web manifest for installability
- Responsive design for various screen sizes

# React Native is to Expo as React.js is to Next.js
You're still using React Native to build the components but Expo is the framework that takes the development of React Native apps to the next level
- Ex: Instead of using the Image component from react-native, use the Image component from the expo-image dependency instead just like in Next.js when you use 'next/image' instead of regular <img /> elements.
- Other Similarities 
   - Like Next.js, Expo uses file-based routing. 
   - Layouts and Pages


# Framework vs Stylesheets: That's your choice
- There are several frameworks like NativeWind(Tailwind CSS for React Native) but it seems the general recommendation is to just use the Stylesheet component in React Native, but that was months ago when researching the best styling tips for development was done. Whatever you choose, if you decide to make this available for iOS and Android, remember it should be available for the web as well.


## Additional Notes

1. The app uses Expo Router for navigation
2. TypeScript is configured with strict mode enabled
3. The project uses the Inter font family
4. Environment variables should be configured in the `.env` file
5. The app supports both light and dark themes.