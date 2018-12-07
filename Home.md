## Project Roadmap 2.0
This is the second Roadmap for this project and it focuses on improving the app's usability. Essentially, improving the app to give users a reason to switch to this app. 
As on 15/11/2018 the app is functional with its core features.

1. - [ ] Prototype a UI Mockup
2. - [ ] UI refinements
   1. - [x] Slide Transition while navigating to and from Settings Activity
   2. - [ ] Button press feedback for ✔ and ⚙
3. - [ ] App usability improvements
   1. - [ ] Separate _completed tasks_ counter for the current task (as shown on the card) and for Work/Break logic
   2. - [ ] Work/Break logic counter resets after *8 hours* of inactivity
   3. - [ ] Volume Sliders for Ticking and ringing sounds
3. - [ ] Task Card Usability
   1. - [ ] UI Refinements
      1. - [ ] Remove "Current Task" and "Change" labels
      2. - [ ] Remove "Work sessions completed" label and replace the numeric count with checkmarks
   2. - [ ] Logic
      1. - [ ] Clicking inside the card allows editing
      2. - [ ] Task name is saved as a SharedPreference. _Only one task name at a time. List not required_
4. - [ ] Service Notification Changes
   1. - [ ] Notifications shows time remaining
   2. - [x] Shouldn't Pop-up when service started
   3. - [x] Icon visibility
5. - [x] Notifications when service ends
6. - [ ] Action Buttons on Notifications
   1. - [x] Buttons required when Pomodoro Timer is running: _1. ✔ Complete_ and _2. ❌ Cancel_
   2. - [ ] Button required when Pomodoro Session is complete: _1.▶ Start Break_
   3. - [x] Button required when Break Timer is running: _1. ❌ Cancel Break_
   4. - [ ] Button required when Break is complete: _1.▶ Start Pomodoro_