### Profile/User
| Responsibilities | Collaborators|
| ---------------- | -------------|
| Store name | Entrant |
| Store email | Organizer |
| Store password | Admin |
| Store phone number (optional) | FirebaseDB |
| Store account preferences |  |
|  |  |
|  |  |
|  |  |
|  |  |

### ProfileManager
| Responsibilities | Collaborators|
| ---------------- | -------------|
| method to create profile | Profile |
| method to update profile |  |
| method to delete profile |  |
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
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### EventManager
| Responsibilities | Collaborators |
| ---------------- | -------------|
| method to create event | Event |
| method to update event |  |
| method to delete event |  |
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

### QRService
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### FirebaseDB
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | Profile |
|  |  |
|  |  |
|  |  |
|  |  |

### EventFilter
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  | FirebaseDB |
|  | EventSearch |
|  |  |
|  |  |
|  |  |

### EventSearch
| Responsibilities | Collaborators|
| ---------------- | -------------|
|  |  |
|  |  |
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
