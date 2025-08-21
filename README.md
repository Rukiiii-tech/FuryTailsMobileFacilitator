# Furry Tails Pet Care - Facilitator App

A comprehensive Flutter application for pet care facility management, featuring automated feeding systems and manual feeding controls.

## Features

### 🏠 Home Dashboard
- **Device Status Monitoring**: Real-time ESP8266 device connectivity status
- **Quick Manual Feeding**: Direct access to feed active boarding pets
- **Today's Feeding Schedule**: Overview of all scheduled feedings
- **Active Pet Management**: View and manage all current boarding pets

### 🍽️ Manual Feeding Controls
- **Dedicated Manual Feeding Section**: Prominent controls for immediate feeding
- **Device Testing**: Test ESP8266 connectivity and servo motor functionality
- **Feeding History Logging**: Automatic logging of all manual feedings
- **Real-time Status Updates**: Live device status and connection monitoring

### 📅 Feeding Schedule Management
- **Facilitator Schedule Setting**: Set and manage pet feeding schedules
- **Multiple Feeding Times**: Configure multiple daily feeding times per pet
- **Food Type Management**: Track food brands and quantities
- **Schedule Synchronization**: Send schedules to ESP8266 devices

### 📊 Feeding History
- **Comprehensive Logging**: Track all feeding activities
- **Manual vs Automatic**: Distinguish between manual and scheduled feedings
- **User Attribution**: Track which facilitator performed each feeding

## Manual Feeding Functionality

### Home Page Manual Feeding
The home page provides quick access to manual feeding for all active boarding pets:

1. **Device Status Card**: Shows ESP8266 connection status with refresh capability
2. **Quick Manual Feeding Card**: Lists all active boarding pets with individual "Feed" buttons
3. **Today's Feeding Schedule Card**: Displays current feeding schedules for reference

### Set Feeding Schedule Page Manual Feeding
Enhanced manual feeding controls in the feeding schedule page:

1. **Device Controls Section**: Basic connectivity and servo testing
2. **Manual Feeding Section**: Dedicated section with prominent controls including:
   - Device status indicator
   - Large "TRIGGER FEEDING" button
   - Servo test functionality
   - Feeding information display

### How to Use Manual Feeding

1. **From Home Page**:
   - Navigate to the home tab
   - Check device status (green = connected, red = disconnected)
   - Find the pet you want to feed in the "Quick Manual Feeding" section
   - Tap the "Feed" button next to the pet's name
   - Confirm the feeding action

2. **From Feeding Schedule Page**:
   - Open a boarding booking
   - Scroll to the "Manual Feeding Control" section
   - Check device status and refresh if needed
   - Tap "TRIGGER FEEDING" to dispense food
   - Use "Test Servo" to verify device functionality

### Device Communication

The app communicates with ESP8266 devices via HTTP requests:

- **IP Address**: `192.168.43.45` (configurable in NetworkHelper class)
- **Endpoints**:
  - `GET /ping` - Test connectivity
  - `GET /status` - Get device status
  - `POST /trigger_feeding` - Trigger manual feeding
  - `POST /test_servo` - Test servo motor
  - `POST /set_schedule` - Send feeding schedule

### Error Handling

- **Connection Retry**: Automatic retry mechanism (3 attempts) for failed requests
- **User Feedback**: Clear success/error messages with color-coded notifications
- **Troubleshooting**: Built-in connection testing and status monitoring
- **Graceful Degradation**: App continues to function even if device is offline

## Technical Requirements

### Dependencies
- Flutter SDK: ^3.7.2
- Firebase Core: ^2.27.1
- Firebase Auth: ^4.17.9
- Cloud Firestore: ^4.17.5
- HTTP: ^1.4.0
- Intl: ^0.18.0

### Device Requirements
- ESP8266 device with WiFi connectivity
- Servo motor for food dispensing
- Compatible firmware supporting the required HTTP endpoints

## Setup Instructions

1. **Clone the repository**
2. **Install dependencies**: `flutter pub get`
3. **Configure Firebase**: Add your Firebase configuration files
4. **Update ESP8266 IP**: Modify the IP address in `NetworkHelper` class
5. **Run the app**: `flutter run`

## Security Considerations

- All manual feedings are logged with user attribution
- Device communication uses HTTP (consider HTTPS for production)
- Firebase authentication required for all operations
- Feeding history is stored securely in Firestore

## Future Enhancements

- [ ] Real-time device status updates
- [ ] Feeding amount customization per manual feeding
- [ ] Push notifications for feeding reminders
- [ ] Advanced scheduling with recurring patterns
- [ ] Device firmware update capabilities
- [ ] Multi-device support for larger facilities
