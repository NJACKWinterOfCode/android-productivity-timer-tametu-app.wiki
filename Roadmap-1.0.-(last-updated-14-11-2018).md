## Project Roadmap 1.0
This is a rough roadmap of this project and is intended towards providing students a list of features that are required in this project and help them plan on how to get there.

1. - [x] Create a basic UI
   1. - [x] TextView for CountDownTimer
   2. - [x] Row of Buttons at the bottom
      1. - [x] Left - Complete Session (Prematurely)
      2. - [x] Center - Start / Cancel Session / Break
      3. - [x] Right - Open Settings Activity
   3. - [x] A Card which contains
      1. - [x] Current Task name
      2. - [x] Tickmarks indicating number of completed sessions
2. - [x] Java Logic for CountDownTimer TextView
3. - [x] Java Logic for Work / Break Cycles (Shared Preferences preferably)
4. - [x] Create a Settings Activity which opens by the Settings Button
    1. - [x] 3 Spinners each for Session, Short Break, and Long Break duration (Use Share Preferences)
    2. - [x] Java Logic for Spinners
5. - [x] Java Logic for the 'Complete Session Button'
6. - [x] Alert Dialog that pops at the end of a session
    1. - [x] XML Layout. --> Contains: Start Short Break, Start Long Break, and Skip Break buttons.
    2. - [x] Java logic for the Alert Dialog
7. - [x] Timer as a Foreground Service to prevent app from accidentally stopping
    1. - [x] Custom Notification Design for when the App is running in Background.
5. - [x] Design App logo as per Material Guidelines
6. - [ ] UI Improvement as per Material Guidelines