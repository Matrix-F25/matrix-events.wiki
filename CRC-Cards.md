## Profiles (Entrant, Organizer, Admin)

### Profile
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores name | Entrant |
| Stores email | Organizer |
| Stores password | ProfileManager |
| Stores optional phone number |  |
| Stores account preferences | |
|  |  |

### ProfileManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Create profiles | EntrantList |
| Read profiles | OrganizerList |
| Update profiles | EntrantDBConnector |
| Delete profiles | OrganizerDBConnector |
|  | Admin |
|  |  |

### EntrantDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Connects to Firestore database | ProfileManager |
| Writes entrants to FirestoreDB |  |
| Reads entrants from FirestoreDB |  |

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
| Model an entrant in the system  | Profile |
|  | EntrantList |
|  | EventManager |
|  | Notification |
|  |  |
|  |  |

### Organizer
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Model an organizer in the system  | Profile  |
|  | OrganizerList |
|  | EventManager |
|  | Notification |
|  |  |
|  |  |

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
| Create events | EventList |
| Read events | EventDBConnector |
| Update events | QRCodeGenerator |
| Delete events | PosterList |
| Saves events to the DB |  |
|  |  |
|  |  |
|  |  |
|  |  |


### EventDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Connects to Firestore database | EventManager |
| Writes events to FirestoreDB |  |
| Reads events from Firestore DB|  |

### EventList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Hold a collection of events | Event |
| Provide ability to add, update, and delete events | EventManager |
|  | EventFIlter  |

### Event
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Model an event in the system | EventManager |
| Provide getter and setter methods | EventList |
| Hold the event’s name, description, poster, and all necessary dates | Location |
|  | Organizer |
|  | Entrant |
|  | WaitList |
|  | AcceptedList |
|  | DeclinedList |
|  | PendingList |
|  | QRCode |
|  | Poster |

### EventFilter
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Container for filter parameters during event search | EventList |
|  |  |

### Waitlist
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store entrants in the waiting list of an event | Event |
| Select random entrant in the list and remove that entrant | EntrantList |
| Notify entrants in the list they have NOT been selected | Organizer |
|  |  |

### PendingList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store entrants in the pending list of an event | Event |
| Notify entrants in the list they have been selected | Organizer |
|  | EntrantList |
|  |  |

### DeclinedList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store entrants in the cancelled list of an event | Event |
|  | EntrantList |

### AcceptedList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store entrants in the accepted list of an event | Event |
| Export entrants to CSV | Notification |

### PosterList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Hold a collection of posters | Poster |
| | Event Manager |

### Poster
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store a poster image | Event |
| Getter and settlers for image and important attributes | PosterList |
|  |  |

### Location
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store a geolocation (coordinates) | Map |
| | Event |

### Map
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Model a map | Location |
| Store a list of locations on the map | Waitlist |

### QRCode
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store a QRCode image | Event |
| Provide encoded QRCode data when queried | QRCodeGenerator |

### QRCodeGenerator
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Generate a unique QRCode for an event  | EventManager |
| | QRCode |

## Notifications

### Notification
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store a string message from an organizer to an entrant | Entrant |
| Tracks read / unread status for receiving entity (always entrant) | Organizer |
| | NotificationList |

### NotificationList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores a list of notifications | Notification |
|  | NotificationManager |
|  |  |

### NotificationManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Create notifications | NotificationList |
| Read notifications | NotificationDBConnector |
| Update notifications | Admin  |
| Delete notifications |  |
| Send notifications to NotificationList |  |

### NotificationDBConnector
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Connects to Firestore database | NotificationManager |
| Writes notifications to FirestoreDB |  |
| Reads notifications from FirestoreDB |  |

