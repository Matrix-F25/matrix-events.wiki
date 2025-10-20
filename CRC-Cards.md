### Profile/User
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores name | Entrant |
| Stores email | Organizer |
| Stores password | Admin |
| Stores phone number (optional) | FirebaseDB |
| Stores account preferences | |
|  |  |
|  |  |
|  |  |
|  |  |

### ProfileManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Method to create profile | Profile |
| Method to update profile | FirebaseDB |
| Method to delete profile |  |
| Method to upload profile |  |
|  |  |
|  |  |
|  |  |

### Entrant
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Profile |
|  | Event |
|  |  |
|  |  |
|  |  |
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

### Admin
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Profile |
|  | Event |
|  |  |
|  |  |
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
|  |  |
|  |  |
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
|  | Entrant |
|  |  |
|  |  |
|  |  |

### CancelledList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores entrants in the cancelled list of an event | Event |
|  | Entrant |
|  |  |
|  |  |
|  |  |

### AcceptedList
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores entrants in the accepted list of an event | Event |
|  | Entrant |
|  |  |
|  |  |
|  |  |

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

### EventManager
| Responsibilities | Collaborators |
| ---------------- | -------------|
| Method to create event | Event |
| Method to update event | FirebaseDB |
| Method to delete event | Organizer |
| Method to upload event | |
| Saves to the DB | |
| Shows filtered events | |
| | |

### Poster
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store poster image | Entrant |
| Pop up on interaction | Organizer |
|  | Admin |
|  |  |
|  |  |
|  |  |
|  |  |

### PosterManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| method to create poster | Poster |
| method to update poster | |
| method to delete poster | |
|  |  |
|  |  |
|  |  |
|  |  |

### Notification
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### QRCode (could be Java library?)
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | QRCodeManager |
|  |  |
|  |  |
|  |  |
|  |  |

### QRCodeManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | QRCode |
|  |  |
|  |  |
|  |  |
|  |  |


### QRService
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | QRCode |
|  | Camera |
|  |  |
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
| Stores all the profile data for every account | Profile |
| Is queried to get  |  |
|  |  |
|  |  |
|  |  |

### EventFilter
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Method to filter event by open/filled | FirebaseDB |
| Method to filter event by date | EventSearch |
|  |  |
|  |  |
|  |  |

### EventSearch
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | FirebaseDB |
|  | EventFilter |
|  |  |
|  |  |
|  |  |

### Location
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### Map
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
