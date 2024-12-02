# CRC Cards

## User

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents an app user | |
| Has user information such as userId, name, profile picture, isOrganizer and isAdmin flag, email, phone number, and a notification opt out | |

## Facility

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents a facility that is owned by a user that is an organizer | User |
| Has a facility id, organizer id, name, and description ||

## Event

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents an event that is created by an organizer | User |
| Holds information about the specifics about the event such as the name, image, description, max entrants, start date, end, date, deadline to register, and whether the event requires geolocation ||
| Also holds a unique event id (document id), organizer id, and facility id ||

## Signup

| Responsibilities | Collaborators |
| -----------------| --------------|
| Represents the a user signing up for an event | User |
| Takes an event and a user and makes a document disclosing the relationship | Event |
| Also holds some specifics of the relationship like a timestamp and a flag for if the user cancels the signup ||

## Notification

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## ProfileView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to display information about a user| User |
| Has an edit button that send the user to the EditProfileView ||

## EditProfileView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to edit user information | User |
| Returns to ProfileView after edit is complete ||
| Can add/edit the user's name, photo, email, etc. ||
|| UserController |

## AdminProfilesView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an administrator to browse the profiles of users | User |
|| AdminProfileViewManager |

## ProfileInfoView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## FacilityView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## AddFacilityView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## EditFacilityView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## FacilityInfoView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## EventsView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows a user to see their events (events made and events joined) | Event |
| Displays events that an Entrant has scanned the QR code for | User |
| Displays the events that the user has created (if they are an Organizer) | EventViewModel |
| Displays all events for administrators to browse ||
| All events should be clickable to call the EventViewModel and display the EventInfoView ||
| Displays an add event button if the user is an organizer, which calls the EventViewModel to display the CreateEventView ||


## EditEventView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an organizer to edit the details of an event | EventViewModel |
| Once event is edited it calls the EventViewModel to go back to the EventsView | Event |
| Calls the DatePickerService when choosing the start, end, and registration dates | DatePickerService |

## CreateEventView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an organizer to create an event | EventViewModel |
| Once the Event is created it calls the EventViewModel to go back to the EventsView | Event |
| Calls the DatePickerService when choosing the start, end, and registration dates | DatePickerService |

## EventInfoView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows a user to view both their created and waitlisted/joined events | Event |
| Displays the edit event button that calls the EventViewModel which sets up the EditEventView with the given event | EventViewModel |
| If the event is clicked off, it calls the EventViewModel to go back to the EventsView||

## EventMapView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## ManageQRCodeView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## NotificationMessageInputView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## ScannedEventView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## ViewEnrantsView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## DatePickerView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## NotificationDialogView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## AdminBrowseImagesView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an administrator to browse the event poster images | Event |
|| AdminBrowseImageViewModel |

## AdminBrowseImageInfoView

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## ScanQRCodeView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Calls the QRScannerService | QRCode |
| Calls the ScanQRCodeViewModel to go to the EventInfoView for the given event | QRScannerService |

## ProfileViewModel

| Responsibilities | Collaborators |
| -----------------| --------------|
| Acts as a middleman between a User and a view that uses or displays user data | ProfileView |
|| EditProfileView |
|| AdminProfilesView|

## AdminBrowseImagesViewModel

| Responsibilities | Collaborators |
| -----------------| --------------|
| Acts as a middleman for showing the AdminBrowseImagesView | AdminBrowseImagesView |

## EventsViewModel

| Responsibilities | Collaborators |
| -----------------| --------------|
| Acts as a middleman between an Event and a view that uses or displays event data | QRCodeService |
|| CreateEventView |
|| EditEventView |
|| EventInfoView |
|| Events |

## ScanQRViewModel

| Responsibilities | Collaborators |
| -----------------| --------------|
| Deals with the interactions between the ScanQRView and the EventsViewModel | EventsViewModel |
| ScanQRView |

## EntrantsViewModel

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## NotificationDialogViewModel

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## LotteryService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Performs the lottery-based selection process of waitlisted entrants of an event | Signup |

## QRCodegeneratorService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Creates a QR code for an event | Event |

## NotificationService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Sends a notification to a user | User |

## GetUserLocationService

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## FormatDateservice

## DatePickerService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Opens the Date Pickers for the CreateEventView and the EditEventView | CreateEventView |
|| EditEventView |

## PhotoManagerService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Includes methods to upload, compress, and delete images from the firebase storage | CreateEventView |
| Returns a URI pointing to the location of the saved image in the firebase storage | EditEventView |
| Used to create event posters and profile pictures | EditProfileView |

## PhotoPickerService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Used to access photos from the user's camera roll | CreateEventView |
| Returns a URI pointing to the user's image on their camera roll that can be used to set a temporary image view while the user is finalizing their event or profile | EditEventView |
| EditProfileView ||

## CommonRepository

| Responsibilities | Collaborators |
| -----------------| --------------|
| Includes methods to execute Firestore queries and convert query results into LiveData for easy observation in the application.  | FacilityRepository |
| Supports parsing Firestore documents into specific model objects, with document IDs automatically assigned when applicable. | UserRepository |
|| EventRepository |
|| SignupRepository |

## EventRepository

| Responsibilities | Collaborators |
| -----------------| --------------|
| Provides access to Firestore operations.  | EventsViewModel |
| Provides LiveData-based methods for observing lists of events filtered by criteria. | ScanQrViewModel |

## FacilityRepository

| Responsibilities | Collaborators |
| -----------------| --------------|
| Manages firestore operations related to Facility data.  | ProfileViewModel |
| Provides LiveData-based methods for observing lists of facilities, filtered by criteria such as organizer ID or retrieving all facilities. |  |

## NotificationRepository

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## SignupRepository

| Responsibilities | Collaborators |
| -----------------| --------------|
| Provides access to Firestore operations for managing ignup data.  | EventsViewModel |
| Supports adding, updating, retrieving, and removing signup records, along with providing LiveData-based methods for observing lists of signups filtered by user ID. |  |

## UserRepository

| Responsibilities | Collaborators |
| -----------------| --------------|
| Responsible for handling Firestore operations related to User data management. (adding, updating, retrieving, and removing user records) |  |
| Manages the current user’s real-time data updates via LiveData.  | EventsViewModel |
| Provides methods to retrieve lists of users as LiveData.| ProfileViewModel |
| Includes utility functions for setting the current user and retrieving a user’s unique identifier. | MainActivity |

## EntrantsAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## EventAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## EventsListAdapter
| Responsibilities | Collaborators |
| -----------------| --------------|
| Splits the ui for organized events and events into two seperate pages | EventsView |

## ImageAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## ImageListAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## FacilitiesAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |

## ProfilesAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
|  |  |
