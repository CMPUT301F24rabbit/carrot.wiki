# Notification

## NotificationActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## NotificationController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## NotificationDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## NotificationDBConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## Notification
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

# Event

## EventActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Display an events details | Event |
| Allows a entrant to join the displayed event | EventController |
| | |

## AddEventActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays the fields needed for an Event | EventCrontroller |
| Allows the Organizers to add details  | Event |
| Validates?| |
| If the user confirms this event, the information should be sent to the EventController | |

## EditEventActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays the information stored in the Event | EventController |
| Allow the user to edit, delete or change information displayed | Event |
| Validate any edits made to the Event | |

## EventController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Store the Event | EventActivity |
| Get and keep the most current information | AddEventActivity |
| Get the most current information from the EventDB | EditEventActivity |
| | Event DB |
| | Event |

## EventDBConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Connects to the Firebase Firestore database | Event DB |

## EventDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Create a new Event with | EventDBConnector |
| Update the information in the Firebase Firestore database | Event |
| Read the information of an Event in the Firebase Firestore database | |
| Delete an Event in the Firebase Firestore database |  |

## Event
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Keeps a poster of the Event | |
| Keeps the Date of the Event | |
| Keeps the time of the Event | |
| Keeps the location of the Event | |
| Keeps a brief description of the Event| |
| Keeps the QR data of the Event | |

# List

## WaitListActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## AcceptedListActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## DeclinedListActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## ListController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## ListDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## ListDBConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## List
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

# Map

## MapActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## MapController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## MapDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## MapConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## Map
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

# User

## EntrantActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## OrganizerActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## AdminActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## UserController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## ProfileActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## ProfileController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## UserDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## UserDBConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## User
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

# DBConnector

## QRDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## QRConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## ImageConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |

## ImageDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| | |
| | |
| | |  