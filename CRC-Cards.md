# CRC Cards

## User

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents an app user| |
| Has user information such as userId, name, profile picture, isOrganizer and isAdmin flag, email, phone number, and a notification opt out| |

## Facility

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents a facility that is owned by a user that is an organizer||
| Has a facility id, organizer id, name, and description||

## Signup

| Responsibilities | Collaborators |
| -----------------| --------------|
|||

## Event

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents an event| |

## ProfileView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to display information about a user| Entrant |
|| Organizer |
|| Admin |

## EditProfileView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to edit user information | Entrant |
|| Organizer |
|| Admin |
|| UserController |

## EventEntrantsView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Displays a list of event entrants | EventEntrantsList |
| Has toggleable filters to view entrants that match specific criteria (waitlisted, selected, enrolled, cancelled)| EmbeddedMapView |
|| Entrant |
|| Event |

## EventsView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows a user to see events (displayed events differ based on the type of user)| Event |
| Displays events that an Entrant has scanned the QR code for | Entrant |
| Displays the events that an Organizer has created | Organizer |
| Displays all events for administrators to browse | Admin |


## EditEventView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an organizer or administrator to edit the details of an event | EventController |
|| Event |

## CreateEventView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an organizer to create an event | EventController |
|| Event |

## EventInfoView

| Responsibilities | Collaborators |
| -----------------| --------------|
|||

## EmbeddedMapView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Displays a map showing the geolocation of the users | EventEntrantsList |
| Allows users to click on the map to enter the expanded map view | Event |
|| Entrant |

## ExpandedMapView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Displays a map showing the geolocation of the users | EventEntrantsList |
|| Event |
|| Entrant |

## AdminProfilesView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an administrator to browse the profiles of users | Entrant |
|| Organizer |
|| Admin |

## AdminBrowseImagesView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an administrator to browse the event poster images | Event |

## ScanQRCodeView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to scan the QR Code of an Event | QRCode |

## ProfileViewModel

| Responsibilities | Collaborators |
| -----------------| --------------|
| Acts as a middleman between a User and a view that uses or displays user data | EditProfileView |
|| CreateUserView |

AdminProfilesViewModel

| Responsibilities | Collaborators |
| -----------------| --------------|

## EventsViewModel

| Responsibilities | Collaborators |
| -----------------| --------------|
| Acts as a middleman between an Event and a view that uses or displays event data | QRCodeService |
|| CreateEventView |
|| EditEventView |

## ScanQrViewModel

| Responsibilities | Collaborators |
| -----------------| --------------|

## LotteryService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Performs the lottery-based selection process of waitlisted entrants of an event | EventEntrantsList |

## QRCodeService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Creates a QR code for an event | QRCode |
|| EventController |

## CreateUserService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Creates an entry in the database for a user | Entrant |
| Used when joining the app for the first time | Organizer |
|| UserController |

## WaitlistService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Adds a user to the waitlist of an event | EventEntrantsList |

## NotificationService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Sends a notification to a user | Entrant |

## DatePickerService

| Responsibilities | Collaborators |
| -----------------| --------------|

## PhotoManagerService

| Responsibilities | Collaborators |
| -----------------| --------------|

## PhotoPickerService

| Responsibilities | Collaborators |
| -----------------| --------------|

