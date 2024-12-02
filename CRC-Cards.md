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
| Has a facility id, organizer id, name, facility photo, and description ||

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
| Also takes the users location if the event has geolocation on ||

## Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Represents the Notifications assigned to a user | User |
| Takes a userId, title, message, notification type, and can take an event | Event |
| Can be general or invitation notifications ||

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
| Allows the user to see there profile | User |
| User can click edit to edit the profile | EditProfileView |
|| UserViewModel |

## FacilityView

| Responsibilities | Collaborators |
|------------------|---------------|
| Used to display information about a facility | User |
| Can show the FacilityInfoView | FacilityInfoView |
|| FacilitiesAdapter |
|| ProfileViewModel |

## AddFacilityView

| Responsibilities | Collaborators |
|------------------|---------------|
| Used to add a facility to the current user | User |
|| ProfileViewModel |
|| Facility |

## EditFacilityView

| Responsibilities | Collaborators |
|------------------|---------------|
| Allows the user to edit their facility information | ProfileViewModel |
|| Facility |
|| User |

## FacilityInfoView

| Responsibilities | Collaborators |
|------------------|---------------|
| Show the info for the given facility | FacilityInfoView |
| Gives the user access to edit their facility | EditFacilityView |

## EventsView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows a user to see their events (events made and events joined) | Event |
| Displays events that an Entrant has scanned the QR code for | User |
| Displays the events that the user has created (if they are an Organizer) | EventViewModel |
| Displays all events for administrators to browse | EventAdapter |
| All events should be clickable to call the EventViewModel and display the EventInfoView | EventsListAdapter |
| Displays an add event button if the user is an organizer, which calls the EventViewModel to display the CreateEventView ||


## EditEventView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an organizer to edit the details of an event | EventViewModel |
| Once event is edited it calls the EventViewModel to go back to the EventsView | Event |
| Calls the DatePickerService when choosing the start, end, and registration dates | DatePickerService |
| Organizer cannot edit the geolocation status for an event ||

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
| Initializes and puts markers on the map so organizers can see where their entrants signed up from | EntrantsView |
| Event must have geolocation on to view the Event Map ||
| Can go back to the EntrantsView |  |

## ManageQRCodeView

| Responsibilities | Collaborators |
|------------------|---------------|
| Allows the user to view and save their events QR code | Event |
| Saves QR to a collection in your google photos | EntrantsViewModel |

## NotificationMessageInputView

| Responsibilities | Collaborators |
|------------------|---------------|
| Allows the organizer to create notifications | EntrantsViewModel |
| Once the notification is created, it can be sent to users on different lists | NotificationService |

## ScannedEventView

| Responsibilities | Collaborators |
|------------------|---------------|
| Displays the information for a given event | EventsViewModel |
| If the event requires geolocation it displays a warning message and asks user for permission | Event |
|| GetUserLocationService |

## ViewEnrantsView

| Responsibilities | Collaborators |
|------------------|---------------|
| Displays the entrants for a given event | Entrants |
| Allows the user to filter the event based on list type (waitlist, cancelled list, all entrants) | EntrantsAdapter |
| Organizer can start the lottery, go to the QR Manager, Map (if geolocation is on for the event), or send a notification to selected entrants| EntrantsViewModel |

## NotificationDialogView

| Responsibilities | Collaborators |
|------------------|---------------|
| Takes a notification and displays it to the user in the current view | Notification |
| Depending on the type of notification display the correct popup | Event |

## AdminBrowseImagesView

| Responsibilities | Collaborators |
| -----------------| --------------|
| Allows an administrator to browse the event poster images | Event |
|| AdminBrowseImageViewModel |

## AdminBrowseImageInfoView

| Responsibilities | Collaborators |
|------------------|---------------|
| Admins can see the info about a chosen image | ImagesViewModel |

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
| Works as a middle man for the EntrantsView | Event |
| Has methods to help with all the EntrantsView functionality | SignupRepository |
|  | NotificationRepository |
|  | EventRepository |

## NotificationDialogViewModel

| Responsibilities | Collaborators |
|------------------|---------------|
| Handles business logic for the notification dialog | NotificationService |
| Acts as a middle man for dealing with the notifications | SignupRepository |

## LotteryService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Performs the lottery-based selection process of waitlisted entrants of an event | Signup |
|| EntrantView |

## QRCodegeneratorService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Creates a QR code for an event | Event |

## NotificationService

| Responsibilities | Collaborators |
| -----------------| --------------|
| Sends a notification to a user | User |
| Queries the current users notifications | NotificationRepository |
| Allows for the deletion of notifications ||

## GetUserLocationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Asks user for location permission and gets their location if granted | EventInfoView |
| Used for joining the waitlist in the EventInfoView and the ScannedEventView | ScannedEventView |

## FormatDateservice

| Responsibilities | Collaborators |
|------------------|---------------|
| Takes a date stored as a long and converts it to a Date object | EventInfoView |
|| ScannedEventView |
|| NotificationDialogView |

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
| Provides access to Firestore operations for managing notification data | NotificationViewModel |

## SignupRepository

| Responsibilities | Collaborators |
| -----------------| --------------|
| Provides access to Firestore operations for managing signup data.  | EventsViewModel |
| Supports adding, updating, retrieving, and removing signup records, along with providing LiveData-based methods for observing lists of signups filtered by user ID. |  |

## UserRepository

| Responsibilities | Collaborators |
| -----------------| --------------|
| Responsible for handling Firestore operations related to User data management. (adding, updating, retrieving, and removing user records) |  |
| Manages the current user’s real-time data updates via LiveData.  | EventsViewModel |
| Provides methods to retrieve lists of users as LiveData.| ProfileViewModel |
| Includes utility functions for setting the current user and retrieving a user’s unique identifier. | MainActivity |

## SignupFilterDTO

| Responsibilities | Collaborators |
|------------------|---------------|
| Represents the filter criteria for querying signups | SignupRepository |

## UserSignupEntryDTO

| Responsibilities | Collaborators |
|------------------|---------------|
| Set and get the user attending status | User |

## EntrantsAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Helps display the list of entrants for the the EntrantView | UserSignupEntry |
|| EntrantView |

## EventAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Adapter for displaying the Events in the EventsViewModel | Events |
| Supports clicking on events using the OnEventClickListener | EventsView |

## EventsListAdapter
| Responsibilities | Collaborators |
| -----------------| --------------|
| Splits the ui for organized events and events into two seperate pages | EventsView |
| Interacts with the EventAdapter to display the events | Events |
|| EventAdapter |

## ImageAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| RecyclerView adapter for displaying all images in our database | ImagesView |

## ImageListAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Adapter that populates the actual list of images from the database | ImageView |
| Gets event, profile, and facility images | ImageAdapter |

## FacilitiesAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| RecyclerView adapter for displaying a list facility objects | FacilitiesView |

## ProfilesAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| RecyclerView adapter for displaying a list of user profiles | AdminProfilesView |
