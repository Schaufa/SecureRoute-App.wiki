Welcome to the SecureRoute-App wiki!


App Development Outline – Term Project

I. Project Description

•	App Title: SecureRoute – A Privacy-Focused Navigation App
•	Overview: SecureRoute is an Android-based navigation app that prioritizes user privacy by integrating encrypted location tracking, anonymous route planning, and secure data storage.
•	Goal: To provide users with a secure alternative to mainstream navigation apps, minimizing data exposure while maintaining usability.

II. Problem Addressing

•	Issue: Most navigation apps collect and monetize user location data, posing privacy risks.
•	Solution: SecureRoute uses local processing, encrypted storage, and VPN integration to protect user data.
•	Impact: Empowers users to navigate safely without compromising personal information.

III. Platform

•	Primary Platform: Android (API Level 26+)
•	Development Environment: Android Studio (Electric Eel or later)
•	Target Devices: Smartphones and tablets with GPS capabilities

IV. Front-End / Back-End Support

o	Front-End: 
o	Kotlin-based UI using Jetpack Compose
o	Material Design components for intuitive navigation
o	Geocoder for address resolution
o       Back-End: 
o	Local SQLite database for route history
o	Encrypted storage using Android Keystore
o	Optional Firebase integration for cloud sync (with opt-in privacy controls)

V. Functionality

•	Real-time GPS tracking (with user consent)
•	Route planning with privacy-preserving algorithms
•	Offline map caching
•	VPN toggle for secure network routing
•	Emergency location sharing (encrypted)

VI. Design (Wireframes)

•	Home Screen: Map view with search bar and privacy toggle
•	Route Planner: Input fields for origin/destination, route options
•	Settings: VPN toggle, data permissions, encryption preferences
•	History: Encrypted route logs with timestamp filtering





Changes This Week (v1.3)
- Refactored SQLite helper class for modularity and version control.
- Added forensic logging module to track permission changes and message access.
- Updated wireframes to reflect new forensic features.
- Pushed changes to GitHub with commit: `Week 4 Update: SQLite refactor + forensic logging`