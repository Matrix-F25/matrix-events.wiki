
## Profiles (Entrant, Organizer, Admin)

### Profile
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores name | Entrant |
| Stores email | Organizer |
| Stores password | ProfileManager |
| Stores phone number |  |
| Stores account preferences | |
|  |  |

### ProfileManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Create profiles | EntrantList |
| Read profiles | OrganizerList |
| Update profiles | Entrant |
| Delete profiles | Profile |
|  | Admin |
|  | EntrantDBConnector |
|  | OrganizerDBConnector |
|  |  |

### EntrantDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Connects to Firestore database | ProfileManager |
| Writes entrants to Firestore |  |
| Reads entrants from Firestore |  |

### OrganizerDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Connects to Firestore database | ProfileManager |
| Writes organizers to Firestore |  |
| Reads organizers from Firestore |  |

### EntrantList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Hold a collection of entrants | Entrant |
| Provide ability to add, update, and delete entrants | ProfileManager |

### OrganizerList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Hold a collection of organizers | Organizer |
| Provide ability to add, update, and delete organizers | ProfileManager |

### Entrant
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Model an entrant in the system  | Profile  |
|  | ProfileManager |
|  | EntrantList |
|  | EventManager |
|  | Event |
|  | Notification |
|  | WaitList |
|  | PendingList |
|  | AcceptedList |
|  | DeclinedList |

### Organizer
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Model an organizer in the system  | Profile  |
|  | ProfileManager |
|  | OrganizerList |
|  | EventManager |
|  | Event |
|  | Notification |

### Admin
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Browse and remove user profiles | ProfileManager |
| Browse and remove posters       | EventManager |
| Browse and remove organizers that violate app policy  | NotificationManager |
| Browse and remove notifications |  |


## Events
### EventManager
| Responsibilities | Collaborators |
| ---------------- | -------------|
| Create events | Event |
| Read events | EventDBConnector |
| Update events | QRCodeGenerator |
| Delete events | EventList |
| Saves events to the DB | PosterList |
|  | Entrant |
|  | Organizer |
|  | EventFilter|
| | Poster |


### EventDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Connects to Firestore database | EventManager |
| Writes events to Firestore |  |
| Reads events from Firestore |  |

### EventList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Hold a collection of events | Event |
| Provide ability to add, update, and delete events | EventManager |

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

### PosterList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Hold a collection of posters| poster|
| | Event Manager|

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
| Store user geolocation | Map |
|  | Event |
|  |  |
|  |  |
|  |  |

### Map
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Display User locations for event | Location |
|  | Waitlist |
|  | Event |
|  |  |
|  |  |

### QRCode
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Event |
|  | QRCodeGenerator |

### QRCodeGenerator
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Generate unique QRcodes for newly created events  | EventManager |
| Provide event link or data to the UI after a successful scan | QRCode |
| QR code/ event database | |
|  |  |
|  |  |

## Notifications

### Notification
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores organizer message | Entrant |
| Stores organizer/entrant details | Organizer |
| Tracks read/unread status | NotificationList |

### NotificationList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores notifications | Notification |
| Methods to add and remove notifications | NotificationManager |
|  |  |

### NotificationManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | NotificationList |
|  | NotificationDBConnector |

### NotificationDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Connects to FirebaseFirestore database | NotificationManager |
