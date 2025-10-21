### Profile
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores name | Entrant |
| Stores email | Organizer |
| Stores password | Admin |
| Stores phone number (optional) | FirebaseDB |
| Stores account preferences | ProfileManger|
|  |  |
|  |  |
|  |  |
|  |  |

## Entrant and Organizer

### ProfileManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Method to create profile | Profile |
| Method to update profile | profile, FirebaseDB |
| Method to delete profile | Profile, FirebaseDB   |
| Method to upload profile | FirebaseDB  |
|  |  |
|  |  |
|  |  |

### EntrantDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|

### OrganizerDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|

### EntrantList
| Responsibilities | Collaborators|
| ---------------- | -------------|

### OrganizerList
| Responsibilities | Collaborators|
| ---------------- | -------------|

### Entrant
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Join or Leave waiting list for event  |  Waitlist |
| View available events                 | Event     |
| Accept/ Decline invitation            | Event, Notification    |
| View registration history             |  Profile |
| Update/ Delete profile info           | ProfileManager |
|  |  |

### Organizer
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Profile |
|  | Event |
|  |  |
|  |  |
|  |  |
|  |  |

## Admin

### Admin
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Remove user profiles            | Profile, ProfileManager|
| Remove posters                  | Poster, PosterManger|
| Remove organizers that violate policy  | Organizer, FirebaseDB   |
|  |  |
|  |  |
|  |  |

## Events

### EventManager
| Responsibilities | Collaborators |
| ---------------- | -------------|
| Method to create event | Event |
| Method to update event | FirebaseDB |
| Method to delete event | Organizer |
| Method to upload event | FirebaseDB |
| Saves to the DB | |
| Shows filtered events | EventFilter|
| | |

### EventDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|

### EventList
| Responsibilities | Collaborators|
| ---------------- | -------------|

### Event
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Profile/User (not sure if e,o and a are subclasses) |
|  | Entrant |
|  | Organizer |
|  | Admin |
|  | UIController |
|  | EventManager |
|  | Poster |
|  | Notification |
|  | QRService |

### EventFilter
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Method to filter event by open/filled | FirebaseDB |
| Method to filter event by date | EventSearch |
|  |  |
|  |  |
|  |  |

### Waitlist
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores entrants in the waiting list of an event | Event |
| Select random entrant in the list and remove that entrant | Entrant |
|  |  |
|  |  |
|  |  |
|  |  |

### PendingList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores entrants in the pending list of an event | Event |
|  Deadline for Invitation                        | LotteryEngine, Notification |
|  |  |
|  |  |
|  |  |

### DeclinedList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores entrants in the cancelled list of an event        | Event |
| Remove cancelled entrants from accepted or pending lists | AcceptedList, PendingList|
| updated cancellation data                                | FirebaseDB |
|  |  |
|  |  |

### AcceptedList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores entrants in the accepted list of an event | Event |
| Allow organizer to view and export confirmed list | Organizer |
| Notify entrants/successful registration           | Notification |
| Confirmed participant                             | FirebaseDB |
|  |  |

### PosterManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| method to create poster | Poster |
| method to update poster | Poster |
| method to delete poster | FirebaseDB|
| Upload poster           | FirebaseDB  |
|  |  |
|  |  |
|  |  |

### PosterList
| Responsibilities | Collaborators|
| ---------------- | -------------|

### Poster
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store poster image | Entrant |
| Pop up on interaction | Organizer |
| Delete posters        | Admin |
| organizer upload/update the poster | Organizer,PosterManager |
|  |  |
|  |  |
|  |  |

### Location
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Map |
|  | Event |
|  |  |
|  |  |
|  |  |

### Map
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Location |
|  | Waitlist |
|  |  |
|  |  |
|  |  |

## Notifications and Messages

### NotificationManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |

### NotificationList
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |

### Notification
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |

# WHAT ARE THESE

### QRCode (could be Java library?)
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Generate scannable QR codes containing event links | QRCodeManager |
| Provide QR code image | UIController, Organizer  |
|  |  |
|  |  |
|  |  |

### QRCodeManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Generate unique QRcodes for newly created events  | QRCode,Organizer |
| Provide event link or data to the UI after a successful scan | QRService, UIController |
| QR code/ event database | FirebaseDB |
|  |  |
|  |  |

### QRService
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Handle QR code scanning process using camera  | Camera, QRCodeManager|
| Redirect user to the correct event details  | UIController, Event|
| entrant if the QR code is invalid           |Notification  |
|  |  |
|  |  |

### Camera (???)
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Scans the generated QR code | Entrant |
| Gets data from the QR code | QRService |
| Used by the entrant  | |
|  |  |
|  |  |
|  |  |
|  |  |

### FirebaseDB
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores all the (profile, events, posters, waitlists, notifications) data for every account | Profile,events,posters, waitlists, notifications |
|  create, read, update, and delete                                                         | ProfileManager, EventManager, PosterManager |
| data updates                                                                             | Event, Entrant, Organizer |
|  |  |
|  |  |

### UIController
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Detect user actions | Event |
| Call EventManager to get event data | EventManager |
| Pass event data to UI display |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### Enrollment/Registration
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Entrant Accept/Decline invitation |  Entrant, Event |
| Accepeted Entrant             | AcceptedList, Event |
| Declined entrants             | CancelledList, Waitlist |
| Update event capacity         | Event,FirebaseDB |
| Confirm Registration          | Event, FirebaseDB   |
|       |                       |  |