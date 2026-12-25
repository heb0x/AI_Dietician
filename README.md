AI-Powered Nutrition & Fitness Tracker
A comprehensive Flutter application designed to help users manage their health through smart calorie tracking and AI-driven meal planning. The app integrates with Firebase for data management and uses the Spoonacular API to generate personalized meal suggestions.

 Key Features
AI Meal Generator: Personalized daily meal plans using Spoonacular AI based on user-specific calorie targets.

Smart Dashboard: Real-time tracking of Calories, Macros (Protein, Carbs, Fats), and daily streaks.

Progress Analytics: Interactive weight tracking charts with target weight estimation and 10-day averages.

Personalized Profile: Dynamic calorie goal calculation based on user activity level, age, weight, and height.

Cloud Integration: Secure authentication and real-time data sync using Google Firebase.

## Screenshots

<p align="center">
  <img src="screenshots/screen_01.jpeg" width="200" alt="Screen 1" />
  <img src="screenshots/screen_02.jpeg" width="200" alt="Screen 2" />
  <img src="screenshots/screen_03.jpeg" width="200" alt="Screen 3" />
  <img src="screenshots/screen_04.jpeg" width="200" alt="Screen 4" />
</p>
<p align="center">
  <img src="screenshots/screen_05.jpeg" width="200" alt="Screen 5" />
  <img src="screenshots/screen_06.jpeg" width="200" alt="Screen 6" />
  <img src="screenshots/screen_07.jpeg" width="200" alt="Screen 7" />
  <img src="screenshots/screen_08.jpeg" width="200" alt="Screen 8" />
</p>
<p align="center">
  <img src="screenshots/screen_09.jpeg" width="200" alt="Screen 9" />
  <img src="screenshots/screen_10.jpeg" width="200" alt="Screen 10" />
  <img src="screenshots/screen_11.jpeg" width="200" alt="Screen 11" />
  <img src="screenshots/screen_12.jpeg" width="200" alt="Screen 12" />
</p>
<p align="center">
  <img src="screenshots/screen_13.jpeg" width="200" alt="Screen 13" />
  <img src="screenshots/screen_14.jpeg" width="200" alt="Screen 14" />
  <img src="screenshots/screen_15.jpeg" width="200" alt="Screen 15" />
  <img src="screenshots/screen_16.jpeg" width="200" alt="Screen 16" />
</p>

Tech Stack
Frontend: Flutter (Dart)

Backend: Firebase Auth, Firestore, and Storage.

APIs: Spoonacular API (for AI meal generation).

Charts: fl_chart for data visualization.

State Management: StatefulWidgets with optimized UI logic
)

Installation & Setup
Clone the repository:

Bash

git clone git clone https://github.com/heb0x/AI_Dietician.git
Install dependencies:

Bash

flutter pub get
Firebase Setup:

Create a Firebase project.

Add your google-services.json
API Key:

Get a free API key from Spoonacular.

Add it to your API service file.

 Responsive Design
The app is fully responsive, optimized for various screen sizes using MediaQuery, Wrap, and FittedBox widgets to ensure a seamless experience on both Android and iOS devices.
