# 1% Better Every Day

A React Native mobile application to help you achieve long-term goals through daily incremental improvements. Track your progress, maintain streaks, and visualize your compound growth over time.

## 🎯 Features

### Core Functionality
- **Goal Setting**: Create long-term goals with custom durations
- **Daily Tasks**: Break down goals into manageable daily actions
- **Streak Tracking**: Monitor consecutive days of completion
- **Progress Visualization**: View your improvement with charts and statistics
- **Daily Notifications**: Receive reminders to complete your tasks
- **Stop/Resume Goals**: Pause goals without losing progress

### Key Screens
1. **Today**: Check off daily tasks and track current streaks
2. **Goals**: Create, edit, stop, resume, or delete goals
3. **Progress**: View detailed statistics and compound growth charts
4. **Settings**: Configure notification preferences

## 📱 Technology Stack

- **Framework**: React Native with Expo
- **Navigation**: Expo Router
- **Storage**: AsyncStorage for local data persistence
- **Notifications**: Expo Notifications
- **Charts**: React Native Chart Kit
- **Icons**: Expo Vector Icons
- **Language**: TypeScript

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- For iOS: Xcode and iOS Simulator
- For Android: Android Studio and Android Emulator

### Installation

1. **Install dependencies**:
```bash
cd OnePctBetter
npm install
```

2. **Start the development server**:
```bash
npm start
```

3. **Run on device/simulator**:
- For iOS: Press `i` in the terminal or run `npm run ios`
- For Android: Press `a` in the terminal or run `npm run android`
- For physical device: Scan the QR code with Expo Go app

## 📦 Project Structure

```
OnePctBetter/
├── app/                        # Expo Router app directory
│   ├── (tabs)/                # Tab navigation screens
│   │   ├── index.tsx          # Today screen
│   │   ├── goals.tsx          # Goals management
│   │   ├── progress.tsx       # Progress & statistics
│   │   ├── settings.tsx       # App settings
│   │   └── _layout.tsx        # Tab layout
│   └── _layout.tsx            # Root layout
├── services/
│   ├── StorageService.ts      # Data persistence logic
│   └── NotificationService.ts # Notification handling
├── utils/
│   └── dateUtils.ts           # Date manipulation helpers
├── app.json                   # Expo configuration
├── package.json               # Dependencies
└── tsconfig.json             # TypeScript config
```

## 🔧 Configuration

### Notification Settings
- Default reminder time: 9:00 AM
- Can be customized in Settings screen
- Multiple time options available (6 AM - 9 PM)

### Goal Configuration
- Default duration: 30 days
- Custom durations supported
- Start date: Today (for new goals)
- End date: Calculated based on duration

## 📊 How It Works

### The 1% Rule
If you improve by just 1% every day for a year:
- Day 1: 100%
- Day 365: 3,778% (37.78x improvement)

### Compound Growth Formula
```
Growth = (1.01)^days
```

### Data Storage
All data is stored locally on the device using AsyncStorage:
- Goals with their details
- Daily progress records
- Streak information
- App settings

## 🎨 Design Features

- **Material Design**: Clean, modern UI
- **Color Scheme**: 
  - Primary: Indigo (#6366f1)
  - Success: Green (#10b981)
  - Warning: Amber (#f59e0b)
  - Danger: Red (#ef4444)
- **Responsive**: Adapts to different screen sizes
- **Animations**: Smooth transitions and interactions

## 📱 Building for Production

### Android

1. **Configure app.json**:
   - Update `android.package` with your package name
   - Update `android.versionCode` for new releases

2. **Build AAB**:
```bash
eas build --platform android
```

3. **Build APK** (for testing):
```bash
eas build --platform android --profile preview
```

### iOS

1. **Configure app.json**:
   - Update `ios.bundleIdentifier` with your bundle ID
   - Update `ios.buildNumber` for new releases

2. **Build**:
```bash
eas build --platform ios
```

## 🔐 Permissions

### Android
- `RECEIVE_BOOT_COMPLETED`: Restart notifications after device reboot
- `VIBRATE`: Vibration for notifications

### iOS
- Notification permissions requested at runtime

## 🐛 Troubleshooting

### Notifications not working
1. Check app permissions in device settings
2. Ensure notifications are enabled in Settings screen
3. Verify active goals exist
4. Check notification time is set correctly

### Data not persisting
1. Clear app data and restart
2. Check AsyncStorage permissions
3. Verify no storage errors in logs

### Build issues
1. Clear cache: `expo start -c`
2. Remove node_modules and reinstall: `rm -rf node_modules && npm install`
3. Update Expo CLI: `npm install -g expo-cli@latest`

## 📈 Future Enhancements

Potential features for future versions:
- Cloud sync across devices
- Social features (share progress, compete with friends)
- Advanced analytics and insights
- Goal categories and tags
- Custom notification messages
- Dark mode support
- Export progress data
- Widgets for home screen

## 📄 License

This project is open source and available for personal and commercial use.

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

## 💡 Inspiration

Based on the concept of compound growth and the philosophy that small, consistent improvements lead to remarkable long-term results.

*"We are what we repeatedly do. Excellence, then, is not an act, but a habit." - Aristotle*

---

Built with ❤️ using React Native and Expo
