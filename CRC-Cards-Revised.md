# Notification

## NotificationActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays notifications obtained from Notification Controller | NotificationController |
| Displays options for interacting with notifications (eg. Accept, reject, waitlist) | ProfileController |
| Shows only unread notifications as priority and allows user to mark as read | |
| Allows user to set notification preferences (Opt-in/out for certain types) | |

## NotificationController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Manages notification creation, retrieval, and deletion| NotificationActivity |
| Retrieves the latest notifications, filtering by read/unread status | Notification DB |
| Process user actions taken on notifications (accept/reject/ignore) | |
| Notes failed notification sends and retries when appropriate | |
| Manages notifications expiring after a set time | |

## NotificationDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Store notification data in Firebase Firestore (Incluedes read/unread, accept/ignore/decline) | NotificationDBConnector |
| Retrieve notifications based on type, read status or user preferences | NotificationController|
| Deletes expired notifications | |
| Updates notification status when actions are taken by users | |

## NotificationDBConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Connects to Firebase Firestore database to store/retrieve/update notification data | NotificationDB |
| Ensures data integrity for read/unread and user response tracking | |

## Notification
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Keeps the type of notification (Accepted/Not Accepted) | NotificationDB |
| Keeps the title of the notification | NotificationController |
| Keeps the content/message of the notification | Notification|
| Keeps the time the notification was sent | |
| Expires notification once it's no longer relevant | |
| Tracks whether the notification as been read or not | |
| Supports categorizing notification by type | |
| Keeps/Manages response time window for accepting a notification | |

# Event

## EventActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Display details on an Event retrieved from EventController (date, time, information, location)| Event |
| Provides option for Entrants to join the Event waitlist | EventController |
| Displays the Event status (Capacity reached?) | QRDB |
| Initiates QR Code scan for event access/registration | |

## AddEventActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays the fields for creating an Event (name, location, date, capacity) | EventCrontroller |
| Receives input from the Organizer for Event details and Event post4er | Event |
| Sends validated Event information to EventController for confirmation and storage | ImageDB|
| Generates and displays a unique QR Code linking to the EventActivity | QRDB |

## EditEventActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays Event details retrieved from the Event(name, location, date, capacity) | EventController |
| Allows editing of Event details retrieved from the Event | Event |
| Sends validated edits to the EventController before saving | |

## EventController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Manages the Event data (Creating/updating/retrieving) to ensure it's up to date | EventDB |
| Provides EventActivity with Event data | Event |
| Provides AddEventActivity with Event data | List Controller |
| Provides EditEventActivity with Event data. | NotificationController |
| Manages waitlist operations (add/remove Entrants, track capacity) | QRDB |
| Generates and validates unique QR Code | EventActivity |
| Initiates notifications for selected Entrants and waitlisted Entrants when spots become available | AddEventActivity |
| | EditEventActivity |

## EventDBConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Connects to the Firebase Firestore to manage Event data (Update/store/retrieve) | Event DB |
| Ensures data is consistent for Event details, waitlist, and lottery results | |

## EventDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Stores an Event(details, location, date, time, waitlist) in Firebase Firestore| EventController |
| Track waitlist Entrants and lotter winners for the Event | EventDBController |
| Update/delete event data as needed by the Organizer | ListDB |
| Retrieve event details, Entrant results, and lottery results | Event |

## Event
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Keeps a poster of the Event | Event |
| Keeps the Date of the Event | ImageDB |
| Keeps the time of the Event | MapDB |
| Keeps the location of the Event | QRDB |
| Keeps a brief description of the Event| EventController |
| Keeps the QR data of the Event | |
| Maintains capacity limits, tracking current number of participants | |

# List

## WaitListActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays a waiting list of Entrants | ListController |
| Allows sorting/filtering ? | NotificationController |
| Shows Entrant positions and notifies Organizer if registration period is ending | |

## AcceptedListActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays a list of accepted Entrants | ListController |
| Provides options to remove an Entrant, notifying the next waitlisted Entrant | NotificationController |

## DeclinedListActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays a list of Entrants who declined | ListController |
| Allows Organizer to view the Entrants who have declined/been removed | ListDB | 

## ListController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Add an Entrant to the waitlist, and update ListDB | ListDB |
| Moves an Entrant from the waitlist to acceptedList based on lottery system | EventController |
| Add an Entrant to the declinedList if they decline or are removed from acceptedList | NotificationController|
| Checks event capacity before moving Entrants from waitlist to acceptedList | AcceptedListActivity |
| Sends notifications to Entrants when moved from waitlist to accepted, declined, or removed | WaitListActivity|
| Manage lottery selection of Entrants from waitlist| DeclinedListActivity |
| Provides records/logs of list changes? | EventDB |
| Sorting/filtering function for lists? | |


## ListDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Stores waitlist, declinedList, acceptedList in Firebase Firestore | ListController |
| Updates/Retrieves waitlist, acceptedList, declinedList entries | ListDBConnector |
| Manages list after Event expiration, closing it | |
| Maintain past data/logs | |

## ListDBConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Connects to the Firebase Firestore to manage the waitlist, acceptedList and declinedList | ListDB |
| Ensures the integrity of the data when updating/changing/retrieving lists | |

## List
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Links the list to the specific event | List |
| Keeps the Entrants detials (username and current status in the list) | User |
| Tracks Entrants position within each list, and whether they've accepted/declined/ignored | ListDB |
| | Event |

# Map

## MapActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays a map of the Events location | MapController |

## MapController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Manages and retrieves the map data for display | MapDB |

## MapDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Stores and retrieves the map from Firebase Firestore | MapConnector |

## MapConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Connects to Firebase Firestore for map data access | MapDB |

## Map
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Keeps the location of the Event | Map |

# User

## EntrantActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays a preview of the Entrant's upcoming events | UserController |
| Displays a preview of the Entrant's waitlisted events | List |
| Receives input to scan a QR Code for event details | QRConnector |
| Displays a UI for scanning QR Codes for quick access to event pages | ProfileActivity |
| Provides access to full lists of waitlisted/upcoming events upon user request | ListActivity |
| Displays notifications and updates from Event Organizers and Admins | NotificationActivity |

## OrganizerActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays Events organized by the user | UserController |
| Allows Organizers to start a new Activity for creating a new Event | AddEventActivity |
| Displays UI for viewing profile information | ProfileActivity |
| Provides access to edit and manage the list of created Events | ListActivity |
| Displays notifications related to their created events and any Entrant interactions | NotificationActivity |

## AdminActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays recently created events for moderation and review | UserController |
| Provides a view of images uploaded to Firebase Firestore for monitoring | ImageConnector |
| Displays recently created user accounts for moderation | UserList |
| Allows the Admin to view fuller lists of events, images and users on request | User |

## UserController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Manages access to user profile information and role-based privliges | UserDB |
| Retrieves and updates data for Entrants, Organizers and Admins when needed | NotificationController |
| Provides user role-specific data and interface configurations | EntrantActivity |
| | OrganizerActivity |
| | AdminActivity |

## ProfileActivity
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Displays Entrant profile details, including name, email and optional phone number | ProfileController |
| Allows Entrants to update their profile picture and personal information |ImageConnector |
| Provides options for entrants to manage notification preferences and opt-in/out settings | NotificationActivity |

## ProfileController
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Manages updates to user profile information, including contact details and profile picture | UserDB |
| Validates profile data before storing changes in the database | ImageDB |
| Controls notification preferences for Entrants | NotificationDB |

## UserDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Stores user data, including profile information, and notification settings, in Firebase Firestore | UserDBConnector |
| Update/remove user data when needed for all user types (Entrant, Organizer, Admin) | |
| Retrieves user-specific data (Role/Profile settings) | |

## UserDBConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Connects to Firebase FIrestore to store, update and retrieve user data | UserDB |
| Ensures secure access and retrieval of user profile data | ProfileController |
| Ensures secure access and retrieval of notification data | NotificationController |

## User
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Keeps the users name | User |
| Keeps a users contact information | UserController |
| Keeps a users profile picture | Profile Controller |
| Keeps a users role | UserDB |
| Holds the user's role specific permissions and controls. | EventController |
| Tracks user interactions and status in the waiting list and event registration | |

# DBConnector

## QRDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Stores the QR data related to event registration links/images| QR Connector |
| Retrieves QR Code information for Event access and registration | Event |
| Update/Delete QR code data as needed | Image |

## QRConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Connects to Firebase Firestore to manage QR Code data for Event access | QRDB |
| Connects to Firebase Firestore to manage QR Code for registration access| EventController |
| Generates and retrieves unique QR Code linking to specific Event | |

## ImageConnector
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Connects to Firebase Firestore to store/retrieve image data related to event posters | ImageConnecter |
| Connects to Firebase Firestore to store/retrieve image data related to profile images | Event |
| Manages access to images uploaded by the Organizer or Entrant | EventController |
| | ProfileController |

## ImageDB
| Responsibilities           | Collaborators |
|----------------------------|---------------|
| Store and manage image data in Firebase Firestore (Event posters and Profile pictures) | ImageConnector |
| Update image data when Organizer/Entrants make changes | ImageConnecter |
| Retrieve image data for display in EventActivity and ProfileActivity | Event |
| | User |  