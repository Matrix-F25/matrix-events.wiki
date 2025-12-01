# Sprint 1: November 19 - November 23
## Sprint Planning

#### Stretch Goals
 - **Complete foundational features for Admin Dashboard**
 - **Finalize core Organizer Event Management**
 - **Ensure robust Entrant Profile Functionality**

### REQUIRED Sprint Metrics
 - Everything you make NEEDS unit test - this is part of our deliverables
 - JavaDoc is ALSO part of our deliverables, this is required stuff
 - Update FIGMA as required

### User Stories Planned and Assigned
Albert Ganut: (US XX.XX.XX) [estimated time: ]

 - [x] Implement **Admin Remove Events** (US 03.01.01). Note: This requires the ability to browse events first.
 - [x] Implement **Admin Browse Profiles** (US 03.05.01) for management overview.
 - [x] Implement **Admin Remove Organizers** (US 03.07.01).
 - [x] Implement **Admin Remove Profile** (US 03.02.01).

Greg Madro: (US XX.XX.XX) [estimated time: ]

 - [x] Merge **Pull Request 1** (initial integration).
 - [x] Implement **Entrant Delete Profile** (US 01.02.04).
 - [x] Implement **Entrant Update Name, Email, Phone Number** (US 01.02.02).

Connor McRae: (US XX.XX.XX) [estimated time: ]

 - [x] Implement **Organizer Creates Event, QR Code Generated** (US 02.01.01). **Dependency:** Requires QR code generation logic to be finished.
 - [x] Implement **Entrant Event Signup** (US 01.06.02).
 - [x] Update `EventDetailFragment` to **show the new QR code**.
 - [x] Address minor cleanup: add sign-up `EditText` hints, ensure posters are removed from Firebase on deletion, and hide the poster on `EventDetailFragment` if null.
 - [x] Implement **QR Code Event Details** (US 01.06.01).
 - [x] Resolve many **hotfixes** and crashes identified during testing.

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]

 - [x] Implement the Organizer's view of the **Event Waiting List** (US 02.02.01).
 - [x] Implement the Organizer's view of the **Event Pending List** (US 02.06.01).
 - [x] Implement the Organizer's view of the **Event Declined List** (US 02.06.02).
 - [x] Implement the Organizer's view of the **Event Accepted List** (US 02.06.03). (Note: All list views should be contained within one fragment.)
 - [x] Implement **Organizer Notifies all Entrants on Waiting List** (US 02.07.01).
 - [x] Implement **Organizer Notifies all Pending Entrants** (US 02.07.02).
 - [x] Implement **Organizer Notifies all Cancelled Entrants** (US 02.07.03).
 - [x] Implement **Organizer Cancels Pending Selected Entrants** (US 02.06.04).

Connor Udal: (US XX.XX.XX) [estimated time: ]

 - [x] Create **EventEditFragment** for the Organizer role.
 - [x] Implement **Organizer Enable/Disable Geolocation for Event** (US 02.02.03).
 - [x] Implement **Organizer Update Event Poster** (US 02.04.02).
 - [x] Investigate and fix the **event editing crashing** bug.
 - [x] Fix the bug where a **new poster is uploaded to Firebase on every edit**.

---

# Sprint Planning: November 26 - November 30
## Sprint Planning

### User Stories Planned and Assigned
Connor Udal: (US XX.XX.XX) [estimated time: ]
 - [x] Fix bug with deleting events: **must navigate back to organizer my events** after successful deletion.
 - [x] **EXTRA:** Improve XML Formatting (#94).

Albert Ganut: (US XX.XX.XX) [estimated time: ]
 - [x] Refactor `deleteProfile`: integrate `cancelEventAndNotifyUsers` and `removeFromAllEvents` into `EventManager` for cascading deletion logic.
 - [x] Update **Settings Fragment** UI/logic.
 - [x] Update **Admin Delete Profile** functionality.
 - [x] Ensure **proper poster deletion from Firebase Storage** via `PosterManager.delete()`.
 - [x] Add call to `PosterManager.delete()` in `EventManager.deleteEvent()`.
 - [x] Complete **Admin Delete Posters from DB** and set corresponding event to `poster=null`.
 - [x] **MANDATORY:** Make Admin-viewed profiles **clickable** for drill-down details.
 - [x] **EXTRA:** Implement a generic **Notification Alert** system.

Greg Madro: (US XX.XX.XX) [estimated time: ]
 - [x] Add a search bar with a dropdown menu for filtering by **name, description, and location**.
 - [x] Implement **Event Filter Search** (US 01.01.04).
 - [x] Remove unnecessary in-app elements ("in-app shit").
 - [x] Implement **push notifications** and add **user toggles** for control.
 - [x] Test push notification implementation thoroughly.
 - [x] Implement **Push Notification Opt-Out** (US 01.04.03).
 - [x] Finish **Profile Picture** functionality.
 - [x] Add profile picture to relevant views.
 - [x] Add profile picture to `item_profile_list.xml`.
 - [x] **EXTRA:** Improve XML Formatting (#94).

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]
 - [x] Implement **Organizer Export CSV of Accepted Entrant List** (US 02.06.05).
 - [x] Implement **Organizer Sees Entrant Geolocation** (US 02.02.02) on the entrant detail view.
 - [x] **EXTRA:** Write **Test Cases** (#88).

Connor McRae: (US XX.XX.XX) [estimated time: ]
 - [x] Finalize **Organizer Creates Event, QR Code Generated** (US 02.01.01). (Carry-over)
 - [x] Finalize **Entrant Event Signup** (US 01.06.02). (Carry-over)
 - [x] Finalize update of `EventDetailFragment` to **show the new QR code**. (Carry-over)
 - [x] Complete minor tasks: add sign-up hints, remove posters from Firebase, hide poster if null. (Carry-over)
 - [x] Finalize **QR Code Event Details** (US 01.06.01). (Carry-over)
 - [x] **EXTRA:** Write **Test Cases** (#88).
 - [x] Task: Create **model test cases that use the Firestore database** to guide the team's testing methodology.
 - [x] **Note:** Test cases should be based on User Stories (e.g., TC01: US 01.01.01).

---

# Sprint Planning: November 30 - November 31
## Sprint Planning

### User Stories Planned and Assigned
Connor Udal: (US XX.XX.XX) [estimated time: ]
 - [x] Add application **statistics to the Admin Dashboard** (profiles, events, poster, notifications) and ensure the presentation is informative and engaging.
 - [x] Fragment **XML layout duty** (final UI polish).
 - [x] **Wiki Cleanup** (documentation review/update).
 - [x] **Figma Duty** (update designs/mockups).

Albert Ganut: (US XX.XX.XX) [estimated time: ]
 - [x] **MANDATORY:** Make Admin-viewed profiles **clickable** (Carry-over).
 - [x] **EXTRA:** Implement **Notification Alert** (Carry-over).
 - [x] **Figma Duty** (Contribute to design mockups).
 - [x] Create **User Interface Mockups and Storyboards**: screenshot app pages and connect them with arrows to illustrate user flow.

Greg Madro: (US XX.XX.XX) [estimated time: ]
 - [x] Complete **search bar dropdown for event filtering** (US 01.01.04) (Carry-over).
 - [x] Finish **profile picture functionality** (Carry-over).
 - [x] Add profile picture to relevant views and `item_profile_list.xml` (Carry-over).
 - [x] **EXTRA:** Improve XML Formatting (#94).

Nikolai Philipenko: (US XX.XX.XX) [estimated time: ]
 - [x] Finalize **Organizer Sees Entrant Geolocation** (US 02.02.02) (Carry-over).
 - [x] Remove placeholder image from `item_event` and `event_detail_fragment` if the event poster is null.
 - [x] **EXTRA:** Write **Test Cases** (#88).
 - [x] Implement **push notifications** and add toggles (Carry-over).
 - [x] Test thoroughly and implement **Push Notification Opt-Out** (US 01.04.03) (Carry-over).
 - [x] Apply **differing colors to the Entrant Detail Fragment** based on pending, accepted, or declined status for clear visual feedback.
 - [x] Create **UML** diagrams.
 - [x] **Wiki Cleanup**.
 - [x] **Figma Duty**.
 - [x] Write comprehensive **Javadoc** documentation.

Connor McRae: (US XX.XX.XX) [estimated time: ]
 - [x] Finalize **Organizer Creates Event, QR Code Generated** (US 02.01.01) (Carry-over).
 - [x] Finalize **Entrant Event Signup** (US 01.06.02) (Carry-over).
 - [x] Finalize update of `EventDetailFragment` to **show the new QR code** (Carry-over).
 - [x] Complete minor tasks: sign-up hints, poster deletion from Firebase, and null poster hiding (Carry-over).
 - [x] Finalize **QR Code Event Details** (US 01.06.01) (Carry-over).
 - [x] **EXTRA:** Write **Test Cases** (#88) (Carry-over).
 - [x] Finalize **model test cases that use the Firestore database** for team modeling (Carry-over).
