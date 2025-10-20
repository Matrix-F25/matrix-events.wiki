### Profile/User
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Stores name | Entrant |
| Stores email | Organizer |
| Stores password | Admin |
| Stores phone number (optional) | FirebaseDB |
| Stores account preferences |  |
|  |  |
|  |  |
|  |  |
|  |  |

### ProfileManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Method to create profile | Profile |
| Method to update profile |  |
| Method to delete profile |  |
|  |  |
|  |  |
|  |  |
|  |  |

### Entrant extends Profile
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Profile |
|  | Event |
|  |  |
|  |  |
|  |  |
|  |  |

### Organizer extends Profile
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Profile |
|  | Event |
|  |  |
|  |  |
|  |  |
|  |  |

### Admin extends Profile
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

### Enrollment/Registration
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### Waitlist extends Enrollment/Registration
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### PendingList extends Enrollment/Registration
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### CancelledList extends Enrollment/Registration
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### AcceptedList extends Enrollment/Registration
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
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
| Method to update event |  |
| Method to delete event |  |
|  |  |
|  |  |
|  |  |
|  |  |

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

### QRCode
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | QRCodeManager |
|  |  |
|  |  |
|  |  |
|  |  |

### QRcode
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Camera |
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

### Camera (???)
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | QRService |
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
