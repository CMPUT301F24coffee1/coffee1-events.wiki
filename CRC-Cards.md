# CRC Cards

## Entrant

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents an app user| |
| Has user information such as name and profile picture| |

## Entrant

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents an app user that registers for events| |


## Organizer

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents an app user that creates/organizes events| |
| Has organizer information| |

## Admin

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents an administrator of the app| |

## Event

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents an event| |

## EventEntrantsList

| Responsibilities | Collaborators |
| -----------------| --------------|
| Holds information about user and event registration relationships| |

## QRCode

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents/holds a QR code of an event that users can scan| |

## ProfileView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to display information about a user| UserController |

## ScanQRCodeView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to scan a QR Code| UserController |

## EditProfileView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to edit user profile information | UserController |

## CreateUserView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to sign up for the app | UserController |
| Allows the user to input a name, email, and an optional phone number| Entrant |
|| Entrant |
|| Organizer |
|| Admin |

## EventEntrantsView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Displays a list of event entrants | UserController |
| Has toggleable filters to view entrants that match specific criteria (waitlisted, selected, canceled)| EventEntrantsList |
|| EmbeddedMapView |
|| UserController |

## EventsView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows a user to see events (displayed events differ based on the type of user):<br>Entrants can see the events they have scanned, Organizers can see the events they have created, and admins can browse all events| EventController |
|| UserController |
|| Events |
|| Entrant |
|| Organizer |
|| Admin |

## EventView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Displays event information on the screen | |
| Allows organizers and admins to enter edit mode (on button click) | |

## EditEventView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an organizer or administrator to edit the details of an event | EventController |

## CreateEventView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an organizer to create an event | EventController |
|| Organizer |

## EmbeddedMapView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Displays a map showing the geolocation of the users | EventEntrantList |
| Allows users to click on the map to enter the expanded map view | UserController |

## ExpandedMapView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Displays a map showing the geolocation of the users | EventEntrantList |
|| UserController |

## AdminProfilesView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an administrator to browse the profiles of users ||

## AdminBrowseImagesView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an administrator to browse the event poster images ||

## UserController

| Responsibilities | Collaborators |
| -----------------| --------------|
| Acts as a middleman between a User and a view that uses or displays user data | |

## EventController

| Responsibilities | Collaborators |
| -----------------| --------------|
| Acts as a middleman between an Event and a view that uses or displays event data | QRCodeService |
|| CreateEventView |
|| EditEventView |
|| EventView |
|| EventsView |
|| ExpandedMapView |
|| EmbeddedMapView |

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
| Creates an entry in the database for a user | UserController |
| Used when joining the app for the first time | Entrant |
|| Organizer |
|| Admin |

## WaitlistService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Adds a user to the waitlist of an event | EventEntrantsList |


