# Sprint 1: October 26 - October 29
## Sprint Planning

#### Stretch Goals
 - notification activity UI
 - entrant search activity UI
 - entrant my events activity UI
 - organizer my events activity UI

### REQUIRED Sprint Metrics
 - Everything you make NEEDS unit test - this is part of our deliverables
 - JavaDoc is ALSO part of our deliverables, this is required stuff
 - Update FIGMA as required


### User Stories Planned and Assigned
Connor Udal: (US XX.XX.XX) [estimated time: ]

 - [x] navigation bar fragment (class + .xml), need image buttons that navigate to all activities
 - [x] connect navigation bar to ALL activity pages (constraint layout bottom, right, left)
<img width="358" height="89" alt="image" src="https://github.com/user-attachments/assets/5ecc3b6a-dd34-45e3-ad02-d4e2c588d1cb" />

 - [x] entrant my events <-> organizer my events activity navigation
<img width="398" height="72" alt="image" src="https://github.com/user-attachments/assets/1dfd85b4-1e2f-429a-828c-f3ffbe8c8fcc" />

 - [ ] intent unit tests for navigation bar fragment
 - [ ] intent unit tests for entrant my events <-> organizer my events activity navigation
 - [ ] update uml

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [x] BASIC profile class, profile manager
 - [x] (stretch) BASIC notification class, notification manager
 - [ ] unit tests
 - [ ] update uml

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - [x] create DB, link DB to project
 - [x] design DB schema (what collections we need, determine unique IDs for each collection)
   - profile: device ID
   - event class: Firebase ID (unique to a collection)
   - ... other saved shit
 - [x] BASIC DB connector class
 - [x] BASIC event class, event manager
 - [ ] unit tests
 - [ ] update uml

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [x] rework figma login + signup UI
   - no password, only device ID. 
   - check if device ID exists in DB (query profile manager)
   - If device ID DNE in DB, must input profile information and request profile create from profile manager
   - navigate to event search activity after login / signup
 - [x] assume main activity IS login/sign up activity.
 - [x] have login navigate to search activity, signup to signup fragment, then to search activity
 - [ ] intent unit tests
 - [x] event details fragment mockup
 - [ ] update uml

Greg Madro: (US XX.XX.XX) [estimated time: ]

 - [ ] profile activity UI, includes Settings fragment
 - [ ] update uml

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - [x] event create page fragment
<img width="292" height="632" alt="image" src="https://github.com/user-attachments/assets/6e16fcaf-58a5-4226-bdf4-561bb698dfde" />

 - [x] event list view fragment:
<img width="796" height="145" alt="image" src="https://github.com/user-attachments/assets/8156596b-9544-4169-bfce-cbf6b895a912" />

 - [ ] basic templated entrant search activity UI *** NAVIGATION BAR NOT INCLUDED (Connor Udal is doing this)
<img width="355" height="763" alt="image" src="https://github.com/user-attachments/assets/86d29219-fba9-48a4-b8f4-8e08d9a22948" />

 - [ ] update uml

## Sprint Retrospective
### What went well
* App thats runs, good organization of the project. We now have a good starting point

### What could be improved
* More communication between the team. Do not make assumptions.

## Sprint Review
### Work completed
* Navigation bar
* EventManager and DBConnector

### Work not completed
* Profile
* Unit tests
* UML updates

### Current system state
*

# Sprint 2: October XX - November XX
## Sprint Planning

event list in event search page

click an event and display its details in the event details fragment

join / leave event in event details fragment US 01.01.01 + US 01.01.02

profile page update profile information US 01.02.02

### User Stories Planned and Assigned
Connor Udal: (US XX.XX.XX) [estimated time: ]

 - in search activity: create a listview that display the Events
   - get events from Event manager
   - array adapter from Event class to fragment_event_list_view.xml
   - add on item click listener for the event listview

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - flesh out the profile class
 - Profile manager
   - provide ability to check if profile exists (by device ID)
   - get profile (device ID)

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - signup page create a profile US 01.02.01
 - login button check if device id exists in database
   - if yes go to event search
   - if no toast
 - fix the event details page bruh

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - flesh out Event class
 - Event manager
   - provide ability to check if event exists (by event name)
 - how to do waiting list stuff, add functionality to event manager

Greg Madro: (US XX.XX.XX) [estimated time: ]

 - create Profile activity UI
 - create settings fragment UI
 - connect Profile activity with settings fragment (in the ProfileActivity class, on settings button press, inflate settings fragment)
 - on ProfileActivity class startup, get current Profile from Profile Manager, add these fields into the ProfileActivity UI
 - provide ability to edit these fields
 - on update button press
   - check if all have data
   - call Profile manager update

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - organizer activity: add create event button -> inflate create event fragment
 - get information from create event fragment, use EventManager to create this event
   - check that required fields have been inputted, else toast
   - check with EventManager that name does not already exists, else toast
   - EventManager create event

## Sprint Retrospective
### What went well
* 

### What could be improved
* 

## Sprint Review
### Work completed
* 

### Work not completed
* 

### Current system status
*