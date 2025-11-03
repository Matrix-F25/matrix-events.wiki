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

 - [ ] intent unit tests for navigation bar fragment
 - [ ] intent unit tests for entrant my events <-> organizer my events activity navigation
 - [ ] update uml

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [ ] unit tests
 - [ ] update uml

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - [ ] unit tests
 - [ ] update uml

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [ ] intent unit tests
 - [ ] update uml

Greg Madro: (US XX.XX.XX) [estimated time: ]

 - [ ] profile activity UI, includes Settings fragment
 - [ ] update uml

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - [ ] basic templated entrant search activity UI *** NAVIGATION BAR NOT INCLUDED (Connor Udal is doing this)
 - [ ] update uml

## Sprint Retrospective
### What went well
* App thats runs, good organization of the project. We now have a good starting point

### What could be improved
* More communication between the team. Do not make assumptions.

## Sprint Review
### Work completed

Connor Udal:

 - [x] navigation bar fragment (class + .xml), need image buttons that navigate to all activities
 - [x] connect navigation bar to ALL activity pages (constraint layout bottom, right, left)
 - [x] entrant my events <-> organizer my events activity navigation

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [x] BASIC profile class, profile manager
 - [x] (stretch) BASIC notification class, notification manager

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - [x] create DB, link DB to project
 - [x] design DB schema (what collections we need, determine unique IDs for each collection)
   - profile: device ID
   - event class: Firebase ID (unique to a collection)
   - ... other saved shit
 - [x] BASIC DB connector class
 - [x] BASIC event class, event manager

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [x] rework figma login + signup UI
 - [x] assume main activity IS login/sign up activity.
 - [x] have login navigate to search activity, signup to signup fragment, then to search activity
 - [x] event details fragment mockup

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - [x] event create page fragment
 - [x] event list view fragment

### Work not completed
* Profile
* Unit tests
* UML updates

### Current system state
*

# Sprint 2: October 29 - November 02
## Sprint Planning

### User Stories Planned and Assigned
Connor Udal: (US XX.XX.XX) [estimated time: ]

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [x] flesh out the profile class
 - [x] Profile manager
   - provide ability to check if profile exists (by device ID)
   - get profile (device ID)

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [x] signup page create a profile US 01.02.01
 - [x] login button check if device id exists in database
   - if yes go to event search
   - if no toast

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - [x] in search activity: create a listview that display the Events
   - get events from Event manager
   - array adapter from Event class to fragment_event_list_view.xml
   - add on item click listener for the event listview
 - [x] click an event and display its details in the event details fragment
 - [x] flesh out Event class
 - [x] Event manager
   - provide ability to check if event exists (by event name)
 - [ ] how to do waiting list stuff, add functionality to event manager
 - [ ] automatic lottery selection in DB backend?

Greg Madro: (US XX.XX.XX) [estimated time: ]

 - [ ] create Profile activity UI
 - [ ] create settings fragment UI
 - [ ] connect Profile activity with settings fragment (in the ProfileActivity class, on settings button press, inflate settings fragment)
 - [ ] on ProfileActivity class startup, get current Profile from Profile Manager, add these fields into the ProfileActivity UI
 - [ ] provide ability to edit these fields
 - [ ] on update button press
   - check if all have data
   - call Profile manager update

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - [ ]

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

# Sprint 3: November 02 - November 05
## Sprint Planning

### User Stories Planned and Assigned
Connor Udal: (US XX.XX.XX) [estimated time: ]

 - [ ]

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [ ] organizer activity: add create event button -> inflate create event fragment
 - [ ] get information from create event fragment, use EventManager to create this event
   - check that required fields have been inputted, else toast
   - check with EventManager that name does not already exists, else toast
   - EventManager create event
 - [ ] Test event creation with firebase. Add generated QR Code (new class?)
 - [ ] Poster class. PosterEvent manager ?
 - [ ] change EventDetailsFragment with new information

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [ ] Notification activity UI, notification fragment pop-up
 - [ ] Work with Nik on the Notification class, NotificationManager
 - [ ] Must be ModelView architecture, ie NotificationActivity and NotificationFragment must implement View
    - See EventDetailsFragment on how to do NotificationFragment
 - [ ] Properly dismiss notifications

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - [ ] Work with Albert on the Notification class, NotificationManager
 - [ ] join / leave event in event details fragment US 01.01.01 + US 01.01.02
 - [ ] how to do waiting list stuff, add functionality to event manager
 - [ ] automatic lottery selection in DB backend?
 - [ ] notifications on selected and not selected

Greg Madro: (US XX.XX.XX) [estimated time: ]

 - [ ] Get rid of Account settings 
 - [ ] Add a ProfileSettings class, store setting information
    - Needs a no-arg constructor (required for firestore)
    - Getter and setter for all attributes
 - [ ] Finish / cleanup profile + setting page functionalities
    - profile delete
    - profile logout
 - [ ] Make ProfileActivity and SettingsFragment ModelView (must implement View)
 - [ ] UML !!!! anything and everything

 - [ ] Email Jakaria about what filters EXACTLY should be implemented
 - [ ] Edit the EventSearchActivity to include the UI elements for event search parameters
 - [ ] Only show events corresponding to selected search criteria (do all filtering in the view, in update() ?)

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - [ ] QRCode activity. Work with Connor McRae on the QR code generation. Must be able to access device camera from app.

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