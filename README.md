# Airport Navigator iOS App

A comprehensive iOS application for indoor navigation within airports, specifically designed with Schiphol Airport as an example implementation.

## Features

### 🗺️ **Interactive Airport Map**
- Real-time indoor map showing airport layout
- User location displayed as a blue dot
- Zoom and pan controls for detailed navigation
- Multi-floor support with floor selector
- Grid-based coordinate system

### 📍 **Location Services**
- GPS-based location tracking
- Indoor positioning simulation (in production, would integrate with beacons/WiFi)
- Manual location input via gate numbers or facility selection
- Search functionality for quick location finding
- Accuracy indicators and location validation

### 🚶 **Turn-by-Turn Navigation**
- Pathfinding algorithm with route calculation
- Visual route display on map
- Voice-guided directions (text-based in current implementation)
- Estimated walking time and distance
- Real-time navigation updates

### 🏢 **Facility Discovery**
- Complete airport facility mapping including:
  - ✈️ **Gates** - All departure gates with flight information
  - 🚽 **Restrooms** - Accessible facilities throughout the airport
  - 🍕 **Restaurants** - Dining options with operating hours
  - 🛍️ **Shops** - Retail stores and duty-free shopping
  - 🔒 **Security** - Checkpoint locations
  - ℹ️ **Information** - Help desks and customer service
  - 🛄 **Baggage Claim** - Luggage collection areas
  - 🏧 **ATMs** - Banking and currency exchange
  - 🏥 **Pharmacy** - Medical facilities
  - 🛋️ **Lounges** - Premium waiting areas
  - 📶 **WiFi Zones** - Internet access points
  - 🔌 **Charging Stations** - Device charging areas
  - 🚪 **Entrances/Exits** - Building access points
  - 🛗 **Elevators/Escalators** - Vertical transportation

### 📱 **User Interface Features**
- Intuitive SwiftUI interface
- Dark/light mode support
- Accessibility-friendly design
- Real-time flight information display
- Facility filtering and search
- Location submission modal
- Interactive facility details

## Technical Implementation

### **Architecture**
- **SwiftUI** for modern iOS UI development
- **MVVM** architecture with ObservableObject managers
- **Combine** framework for reactive programming
- **Core Location** for GPS and location services
- **Modular design** with separated concerns

### **Core Components**

#### **Data Models** (`Models/AirportModels.swift`)
- `AirportCoordinate` - Indoor coordinate system with floor support
- `AirportFacility` - Facility information with types and metadata  
- `Gate` - Gate-specific data with flight information
- `AirportMap` - Complete airport layout structure
- `NavigationRoute` - Route planning and instruction system

#### **Location Management** (`Managers/LocationManager.swift`)
- Indoor positioning simulation
- Manual location input handling
- Floor detection and switching
- Location accuracy tracking
- Integration points for real indoor positioning systems

#### **Navigation System** (`Managers/NavigationManager.swift`)
- Pathfinding algorithms (A* implementation ready)
- Route optimization
- Turn-by-turn instruction generation
- Real-time navigation updates
- Emergency routing (nearest exit, restroom, etc.)

#### **User Interface** (`Views/`)
- `AirportMapView` - Main interactive map interface
- `FacilityIconView` - Visual facility representations  
- `LocationSubmissionView` - Manual location input system
- `ContentView` - Root navigation and state management

### **Sample Data** (`Data/SampleData.swift`)
Comprehensive Schiphol Airport data including:
- 30+ gates across terminals A, B, and C
- 50+ facilities covering all essential airport services  
- Multi-floor layout (Basement, Ground, Departure levels)
- Realistic operating hours and facility information
- Walking path network for navigation

## Building and Running

### **Requirements**
- Xcode 15.0 or later
- iOS 17.0+ deployment target
- Swift 5.9+

### **Setup Instructions**

1. **Open the project in Xcode:**
   ```bash
   cd "c:\Users\w104105\Airport"
   open AirportNavigator.xcodeproj
   ```

2. **Configure signing:**
   - Select the project in Xcode navigator
   - Choose your development team
   - Set bundle identifier (e.g., `com.yourname.airportnavigator`)

3. **Build and run:**
   - Select your target device or simulator
   - Press `Cmd+R` or click the Run button
   - Grant location permissions when prompted

### **Permissions Required**
The app requires location access for positioning features. The `Info.plist` includes:
```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>This app needs location access to show your position on the airport map and provide navigation assistance.</string>
```

## Usage Instructions

### **Getting Started**
1. Launch the app
2. Grant location permissions
3. The map will load with Schiphol Airport layout
4. Your location appears as a blue dot (simulated initially)

### **Setting Your Location**
1. Tap the location button (📍) in the top-right
2. Choose input method:
   - **Gate Number**: Enter your gate (e.g., "A12")
   - **Facility**: Select from available facilities  
   - **Search**: Search for locations by name
   - **Manual**: Enter exact coordinates

### **Navigation**
1. Tap any facility icon or gate on the map
2. Select "Navigate Here" from the detail view
3. Follow the green route line and text instructions
4. Use floor selector to change levels when needed

### **Exploring Facilities**
- Tap facility icons to view details
- Use the search function to find specific services
- Check operating hours and descriptions
- Filter facilities by type using the built-in categorization

## Customization for Other Airports

To adapt this app for other airports:

1. **Update `SampleData.swift`:**
   - Replace Schiphol data with your airport's layout
   - Modify coordinates, facility locations, and gate numbers
   - Adjust floor plans and walking paths

2. **Coordinate System:**
   - Define your airport's coordinate bounds in `MapBounds`
   - Map real-world locations to the coordinate system
   - Calibrate with actual measurements

3. **Facility Data:**
   - Update facility names, locations, and operating hours
   - Add airport-specific services
   - Include local amenities and brands

4. **Visual Customization:**
   - Modify colors and icons in `FacilityIconView`
   - Update app branding and styling
   - Customize map appearance and layout

## Future Enhancements

### **Real Indoor Positioning**
- **iBeacon Integration**: Precise location using Bluetooth beacons
- **WiFi Triangulation**: Position based on WiFi access points  
- **Magnetic Field Mapping**: Indoor positioning using device magnetometer
- **Computer Vision**: Location recognition using camera and AR

### **Advanced Features**
- **Real-time Flight Data**: Integration with airport APIs
- **Push Notifications**: Gate changes and boarding alerts
- **Accessibility**: VoiceOver and tactile navigation
- **Offline Support**: Cached maps and offline navigation
- **Multi-language**: International airport support

### **Smart Features**
- **AI Recommendations**: Suggest facilities based on user preferences
- **Wait Time Predictions**: Real-time queue information
- **Social Features**: Share locations with travel companions
- **Travel Itinerary**: Integration with booking systems

## Architecture Benefits

### **Scalability**
- Modular design allows easy feature additions
- Separated data layer enables multiple airport support  
- Protocol-oriented design for flexibility

### **Maintainability**  
- Clear separation of concerns
- Well-documented code with comprehensive comments
- Unit test ready structure

### **Performance**
- Efficient coordinate system for fast calculations
- Optimized rendering for smooth map interaction
- Memory-conscious facility loading

## Support and Documentation

This implementation provides a solid foundation for airport navigation apps with:
- Complete feature set for indoor navigation
- Professional iOS development practices
- Extensible architecture for future enhancements
- Comprehensive documentation and examples

The app demonstrates modern iOS development techniques while solving real-world navigation challenges in complex indoor environments like airports.