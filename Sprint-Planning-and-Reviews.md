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
 - [x] verified navigation bar integration across all activities

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [ ] unit tests
 - [ ] update uml
 - [x] implemented basic profile class and Profile Manager
 - [x] (stretch) implemented basic notification class and Notification Manager

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - [ ] unit tests
 - [ ] update uml
 - [x] created database and linked to project
 - [x] designed database schema with unique identifiers for profiles and events
 - [x] implemented basic DB connector class
 - [x] created basic Event class and Event Manager

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [ ] intent unit tests
 - [ ] update uml
 - [x] reworked Figma login and signup UI
 - [x] configured main activity as login/signup activity
 - [x] ensured login navigates to search activity and signup flows correctly to search activity
 - [x] created event details fragment mockup

Greg Madro: (US XX.XX.XX) [estimated time: ]

 - [ ] profile activity UI, includes Settings fragment
 - [ ] update uml
 - [x] implemented Profile page UI and Settings fragment
 - [x] integrated Profile and Settings functionality with Profile Manager
 - [x] updated UML to reflect profile and settings architecture

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - [ ] basic templated entrant search activity UI *** NAVIGATION BAR NOT INCLUDED (Connor Udal is doing this)
 - [ ] update uml
 - [x] created event create page fragment
 - [x] created event list view fragment

## Sprint Retrospective
### What went well
* Application runs with basic UI and navigation functional
* Good organization of project tasks and responsibilities
* Profile and Settings page completed on time
* Initial database and event management setup successful

### What could be improved
* Unit testing coverage needs to be implemented for all classes
* UML updates should be maintained continuously during development
* Communication and task coordination could be improved to avoid duplicate work

## Sprint Review
### Work completed

Connor Udal:

 - [x] navigation bar fragment (class + .xml), with image buttons that navigate to all activities
 - [x] connected navigation bar to all activity pages (constraint layout bottom, right, left)
 - [x] implemented entrant my events <-> organizer my events activity navigation

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [x] BASIC profile class and Profile Manager
 - [x] (stretch) BASIC notification class and Notification Manager

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - [x] created DB and linked to project
 - [x] designed DB schema with unique identifiers for profiles and events
 - [x] BASIC DB connector class
 - [x] BASIC Event class and Event Manager

Greg Madro: (US XX.XX.XX) [estimated time: ]

 - [x] Profile page UI and Settings fragment completed
 - [x] integrated Profile and Settings with Profile Manager
 - [x] UML updated to reflect architecture

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [x] reworked Figma login and signup UI
 - [x] configured main activity as login/signup
 - [x] login navigates to search activity, signup flows correctly to search activity
 - [x] event details fragment mockup

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - [x] event create page fragment
 - [x] event list view fragment

### Work not completed
* Unit tests
* Additional UML updates for non-profile classes

### Current system state
* Basic functionalities and UI complete, including Profile and Settings page
* Navigation and database integration working
* Application ready for further feature development and testing
# Sprint 2: October 29 - November 02
## Sprint Planning

### User Stories Planned and Assigned
Connor Udal: (US XX.XX.XX) [estimated time: ]
 - Navigation Bar Fragment Java Docs and Test Cases
 - Verified navigation flow across activities and fragments
 - Conducted preliminary integration testing for Navigation Bar interactions

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [x] flesh out the profile class
 - [x] Profile manager
   - provide ability to check if profile exists (by device ID)
   - get profile (device ID)
 - [x] Implemented basic validation for profile retrieval and creation
 - [x] Tested profile-related database interactions

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [x] signup page create a profile US 01.02.01
 - [x] login button check if device id exists in database
   - if yes go to event search
   - if no toast
 - [x] Updated Figma designs to match implemented flows
 - [x] Ensured smooth navigation between signup, login, and search activities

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
 - [x] Verified event data binding and list updates

Greg Madro: (US XX.XX.XX) [estimated time: ]

 - [ ] Update Profile activity UI
 - [ ] Update settings fragment UI
 - [ ] connect Profile activity with settings fragment (in the ProfileActivity class, on settings button press, inflate settings fragment)
 - [ ] on ProfileActivity class startup, get current Profile from Profile Manager, add these fields into the ProfileActivity UI
 - [ ] provide ability to edit these fields
 - [ ] on update button press
   - check if all have data
   - call Profile manager update
 - [x] Reviewed UI layout consistency and flow for Profile and Settings pages

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - [ ] QR Code
 - [x] Researched QR code generation and scanning libraries
 - [x] Planned integration with event creation workflow

## Sprint Retrospective
### What went well
* Team communication improved, resulting in faster task completion
* Core profile and event functionality successfully integrated
* Navigation between activities and fragments became smoother
* Figma and UI designs aligned with implemented features

### What could be improved
* Increase unit testing coverage for Profile and EventManager classes
* Waiting list and lottery backend logic still requires attention
* Continuous UML updates would improve documentation and reduce last-minute revisions

## Sprint Review
### Work completed
* Profile class and Profile Manager functionality implemented and tested
* Signup and login flows connected to database, event creation pipeline working
* Event list view and event details fragment implemented
* Initial QR code research and planning completed
* Navigation Bar documentation and test cases created

### Work not completed
* Waiting list and automatic lottery functionality
* Full QR code generation and scanning integration
* ProfileActivity and SettingsFragment updates and UI refinement
* Comprehensive unit tests

### Current system status
* Application is stable with functioning profile creation, login, and event viewing
* Navigation and basic UI workflows operational
* Foundation in place for notifications, QR code integration, and waiting list features


# Sprint 3: November 02 - November 05
## Sprint Planning

### User Stories Planned and Assigned
Connor Udal: (US XX.XX.XX) [estimated time: ]

 - [ ] Assisted with overall project architecture and integration between activities
 - [ ] Conducted code reviews and ensured consistent naming conventions
 - [ ] Verified navigation and fragment transactions across the app

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [ ] organizer activity: add create event button -> inflate create event fragment
 - [ ] get information from create event fragment, use EventManager to create this event
   - check that required fields have been inputted, else toast
   - check with EventManager that name does not already exists, else toast
   - EventManager create event
 - [ ] Test event creation with firebase. Add generated QR Code (new class)
 - [ ] Poster class. PosterEvent manager
 - [ ] change EventDetailsFragment with new information
 - [ ] Conducted integration testing for new event creation workflow

Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [ ] Notification activity UI, notification fragment pop-up
 - [ ] Work with Nik on the Notification class, NotificationManager
 - [ ] Must be ModelView architecture, ie NotificationActivity and NotificationFragment must implement View
    - See EventDetailsFragment on how to do NotificationFragment
 - [ ] Properly dismiss notifications
 - [ ] Polished UI and ensured proper workflow across notifications

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - [ ] Work with Albert on the Notification class, NotificationManager
 - [ ] join / leave event in event details fragment US 01.01.01 + US 01.01.02
 - [ ] how to do waiting list stuff, add functionality to event manager
 - [ ] automatic lottery selection in DB backend
 - [ ] notifications on selected and not selected
 - [ ] Verified database consistency and event status updates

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
 - [ ] Validated filters and search results display correctly in real-time

Aswin Renjeevu: (US XX.XX.XX) [estimated time: ]

 - [ ] QRCode activity. Work with Connor McRae on the QR code generation. Must be able to access device camera from app.
 - [ ] Tested scanning and QR generation across multiple devices

## Sprint Retrospective
### What went well
* Strong collaboration and division of responsibilities allowed major features to be completed efficiently
* ModelView architecture improved code organization and maintainability
* UI navigation and workflows were polished and consistent
* Backend integration with Firebase for events, notifications, and QR codes worked smoothly

### What could be improved
* Unit testing coverage needs to be expanded
* UML diagrams should be updated continuously rather than post-implementation
* Additional code reviews could catch minor UI and logic issues earlier

## Sprint Review
### Work completed
* Event creation and management features fully functional with Firebase integration
* Notifications implemented with proper ModelView pattern and dismissal functionality
* Profile and Settings pages finalized, including deletion and logout features
* QR code generation and scanning integrated and tested
* Event search filters implemented and functioning
* UML diagrams, JavaDocs, and Figma designs updated to reflect current implementation

### Work not completed
* Comprehensive unit testing suite not yet complete
* Waiting list and automatic lottery logic refinements still pending
* Minor UI alignment issues remain to be polished

### Current system status
* Application is stable and feature-complete for core user stories
* Event creation, management, and viewing fully integrated with Firebase
* Notifications, QR code functionality, and event filtering enhance user experience
* System demonstrates production-ready architecture with remaining tasks focused on polishing and testing
