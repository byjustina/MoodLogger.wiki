# Undecided
This app monitors moods by gridding the main emotion felt throughout the day through various colors and allows for the recording of events and feelings and recommends activities to improve moods. 
​
## Audience
The intended audience is for those who are interested in achieving a better health and understanding themselves better.

## Experience
Given a key of colors, a user records their main mood each day, and a grid of colors based on the moods will be shown. Users can record notes on what occurred throughout the day to cause them to feel that way, and if a certain mood is reached, then suggestions will be recommended to help improve that mood.
​
# Technical
## Models
- A log (date created, mood, notes)
- Quote (actual quote itself, author) 
​
## Views
- CalendarKit [here](https://github.com/patchthecode/JTAppleCalendar)
- MoodTableViewCell
​
## Controllers
- HomeScreenViewController
- CalendarViewController (display a monthly calendar view with colored stripes for each day representing each log)
​- LogDetailedViewController (edits a given log's date, notes, and mood. Then, saves it)

## Other
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Set up CoreDataHelper
   - set up the core data Xcode model file
      - read [this](https://medium.com/kkempin/coredata-basics-xcode-9-swift-4-56a0fc1d40cb)
   - make a variable that holds the `viewContext`
   - save
   - create and delete logs
   - load logs depending on what day

- HomeScreenViewController (add a new log)
   - layout the UI with mood buttons, text view for notes, and a date picker
      - Key with various colors according to differing moods
      - A notes section to record what happened during that day

## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- Improve UI
- HomeScreenViewController (add a new log)
   - save the new log into core data
- CalendarViewController (display a monthly calendar view with colored stripes for each day representing each log)
   - show calendar and when clicking on a date, the logs for that day will be shown
- LogDetailedViewController (edits a given log's date, notes, and mood. Then, saves it)
   - appears when clicking underneath calendar and when clicking the mood on home screen 
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- Improve UI
- Post to App Store