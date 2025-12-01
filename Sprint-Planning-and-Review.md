# Sprint #1: Nov 19 - Nov 23



albert
US 03.01.01 (admin remove events)
requires browsing events
US 03.05.01 (admin browse profiles)
US 03.07.01 (admin remove organizers)
US 03.02.01 (admin remove profile)

greg
pull request 1
US 01.02.04 (entrant delete profile)
US 01.02.02 (entrant update name, email, phone number)

mcrae
US 02.01.01 (organizer creates event, QR code generated)
need QR generation to finish this
US 01.06.02 (entrant event signup)
please edit the EventDetailFragment to show the new QR code
Minor nonsense (add sign-up EditText hints, remove posters from Firebase as well,hide the poster from EventDetail page if the poster is null, etc.)
US 01.06.01 (QR code event details)
worked on many hotfixes with crashes during testing

nik
this is all one fragment
US 02.02.01 (organizer sees event waiting list)
US 02.06.01 (organizer sees event pending list)
US 02.06.02 (organizer sees event declined list)
US 02.06.03 (organizer sees event accepted list)
US 02.07.01 (organizer notifies all entrants on waiting list)
US 02.07.02 (organizer notifies all pending entrants)
US 02.07.03 (organizer notifies all cancelled entrants)
US 02.06.04 (organizer cancels pending selected entrants)

udal
create EventEditFragment for organizer
US 02.02.03 (organizers enable/disable geolocation for event)
US 02.04.02 (organizer update event poster)
Edit event crashing
New poster every edit in firebase






nov 26 - 30 sprint planning

udal
fix bug with deleting events, must navigate back to organizer my events
EXTRA: Improve XML Formatting #94

albert
refactor deleteProfile, I added “cancelEventAndNotifyUsers” and “removeFromAllEvents” into EventManager
update settings fragment
update admin delete profile
properly delete poster from firebase Storage on PosterManager.delete()
add call to PosterManager.delete() in EventManager.deleteEvent()
complete admin delete posters from DB
set corresponding event to poster=null
MANDATORY: clickable profiles
EXTRA: Notification alert

greg
add search bar dropdown for name, description, location
US 01.01.04 (event filter search)
remove in-app shit
implement push notifications, and add toggles
test thoroughly
US 01.04.03 (push notification opt-out)
finish profile picture stuff
add picture to relative views
add profile picture to item_profile_list.xml
EXTRA: Improve XML Formatting #94

nik
US 02.06.05 (organizer export CSV of accepted entrant list)
US 02.02.02 (organizers see entrant geolocation)
EXTRA: Test Cases #88

mcrae
US 02.01.01 (organizer creates event, QR code generated)
need QR generation to finish this
US 01.06.02 (entrant event signup)
please edit the EventDetailFragment to show the new QR code
Minor nonsense (add sign-up EditText hints, remove posters from Firebase as well,hide the poster from EventDetail page if the poster is null, etc.)
US 01.06.01 (QR code event details)
EXTRA: Test Cases #88
make test cases that use firestore database, we will use this code to model the other cases

TEST CASES SHOULD BE BASED ON USER STORIES, ie TC01: US 01.01.01


nov 30 - 31 sprint planning

udal
add app statistics to the admin dashboard (profiles, events, poster, notifications). make it interesting
fragment XML duty
Wiki Cleanup
Figman Duty

albert
MANDATORY: clickable profiles
EXTRA: Notification alert
Figman Duty
User Interface Mockups and Storyboards
screenshot app pages, connect them with arrows etc

greg
add search bar dropdown for name, description, location
US 01.01.04 (event filter search)
remove in-app shit
finish profile picture stuff
add picture to relative views
add profile picture to item_profile_list.xml
EXTRA: Improve XML Formatting #94

nik
US 02.02.02 (organizers see entrant geolocation)
remove placeholder image from item_event and event_detail_fragment if poster null
EXTRA: Test Cases #88
implement push notifications, and add toggles
test thoroughly
US 01.04.03 (push notification opt-out)
apply differing colours to entrant detail fragment if pending, accepted, or declined
UML
Wiki Cleanup
Figman Duty
Javadoc

mcrae
US 02.01.01 (organizer creates event, QR code generated)
need QR generation to finish this
US 01.06.02 (entrant event signup)
please edit the EventDetailFragment to show the new QR code
Minor nonsense (add sign-up EditText hints, remove posters from Firebase as well,hide the poster from EventDetail page if the poster is null, etc.)
US 01.06.01 (QR code event details)
EXTRA: Test Cases #88
make test cases that use firestore database, we will use this code to model the other cases
