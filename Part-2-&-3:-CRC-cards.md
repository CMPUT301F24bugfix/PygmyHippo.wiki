Some cards haven't been implemented into the project yet. They are still a part of the design we wish to carry out.
Right now the fragments are like the corresponding controller and view combined, this may or may not change in the future. Thus the model and controller cards will remain here until the group discusses which direction to move forward.

**What got added for half way point:**
* All of the fragments
* Databases for those fragments
* Final design of basic model classes
* Adapters for the Admin and organiser browsing

# Event Page
### Event
|Responsibilities|Collaborators|
|:---|:---:|
|Keeps poster, qr-code hashcode, event description, waitlist max size, organizer-ID, location|<a href="#EventPageController">EventPageController</a>|
|Keeps entrants with their user-ID, status (signed-up/invited/etc.), and location|<a href="#Entrant">Entrant</a>|
|Provides functionality on its list of entrants||

### Entrant
|Responsibilities|Collaborators|
|:---|:---:|
|Stores status of entrant for event|<a href="#Event">Event</a>|
|Stores basic information about he entrant to reference and account|<a href="#Account">Account</a>|

### EventPageController
|Responsibilities|Collaborators|
|:---|:---:|
|Sends notification to entrants: selected/canceled/waitlisted/etc. (Organizer)|<a href="#Event">Event</a>|
|Add/remove/update entrants (Organizer)|<a href="#DBHandler">DBHandler</a>|
|Runs lottery: initial draw/replacement/etc. (Organizer)||
|Accept or decline invitation (User)||
|Delete event (Admin)||
|Change information regarding event (Organizer/Admin)||

### EventPageView
|Responsibilities|Collaborators|
|:---|:---:|
|Displays poster, event name, description, date, time, location, qr-code|<a href="#EventPageController">EventPageController</a>|
|Button for accessing organizer's facility profile|<a href="#Event">Event</a>|
|Displays relevant event actions for current permissions||

### EventPageEditView
|Responsibilities|Collaborators|
|:---|:---:|
|Edit fields for poster, event name, description, date, time, location|<a href="#EventPageController">EventPageController</a>|
||<a href="#EventPageModel">EventPageModel</a>|

### EventFragment (User)
|Responsibilities|Collaborators|
|:---|:---:|
|Show event information (name, facility, location, time, description, cost, picture, and status)||
|Updates event list with new user|<a href="#MyEventsFragment (User)">MyEventsFragment (User)</a>|
|Button for accessing organizer's facility profile|<a href="#FaciltyPageView">FaciltyPageView</a>|

### EventFragment (Organizer)
|Responsibilities|Collaborators|
|:---|:---:|
|Show event information (name, facility, location, time, description, cost, picture, status, and leads to entrants)||
|Draws the lottery|<a href="#MyEventsFragment (Organiser)">MyEventsFragment (Organiser)</a>|
|Button for accessing organizer's facility profile|<a href="#FaciltyPageView">FaciltyPageView</a>|

### EventFragment (Admin)
**Note: In the code these functionalities are combined with EventFragment (User)**
|Responsibilities|Collaborators|
|:---|:---:|
|Show event information (name, facility, location, time, description, cost, picture, status, and leads to entrants)|<a href="#FaciltyPageView">FaciltyPageView</a>|
|Button for deleting QR code and Event|<a href="#EventDB">EventDB</a>|
|Button for accessing organizer's facility profile||

### EventDB
|Responsibilities|Collaborators|
|:---|:---:|
|Delete event or QR code|<a href="#EventFragment ">EventFragment </a>|
||<a href="#DBHandler">DBHandler</a>|

# My Events Page
### MyEventsPageModel
|Responsibilities|Collaborators|
|:---|:---:|
|Keeps user-ID|<a href="#MyEventsPageController">MyEventsPageController</a>|
|Keeps events associated with the user-ID||
|Keeps status of each event (waitlisted/signed-up/etc.)||

### MyEventsPageController
|Responsibilities|Collaborators|
|:---|:---:|
|Queries for events associated with user-ID|<a href="#MyEventsPageModel">MyEventsPageModel</a>|
|Updates statuses|<a href="#DBHandler">DBHandler</a>|

### MyEventsFragment (User)
|Responsibilities|Collaborators|
|:---|:---:|
|Shows list of events invited/signed-up/waitlisted|

### MyEventsFragment (Organiser)
|Responsibilities|Collaborators|
|:---|:---:|
|Shows list of events associated with organiser|

### EventArrayAdapter
|Responsibilities|Collaborators|
|:---|:---:|
|Takes a list of events and formats them based on the content view|<a href="#Event">Event</a>|
|Formats the listviews for both MyEventsFragments||<a href="#EventDB">EventDB</a>|

### EventQRViewerFragment
|Responsibilities|Collaborators|
|:---|:---:|
|Allows the organiser to display a qr code for an event|<a href="#PostEventFragment">PostEventFragment</a>|

### QRFragment
|Responsibilities|Collaborators|
|:---|:---:|
|Allows the user to search an event based on a QR code|<a href="#EventFragment">EventFragment</a>||

### PostEventFragment
|Responsibilities|Collaborators|
|:---|:---:|
|Allows the organizer to post an event|<a href="#Event">Event</a>|

### PostEventDB
|Responsibilities|Collaborators|
|:---|:---:|
|Adds new events created by an organiser to Database|<a href="#DBHandler">DBHandler</a>|
||<a href="#PostEventFragment">Post Event Fragment</a>|

### ImageStorage
|Responsibilities|Collaborators|
|:---|:---:|
|Adds and updates event image to Database|<a href="#DBHandler">DBHandler</a>|
||<a href="#PostEventFragment">Post Event Fragment</a>|

# All Page

### MainAcitivity
|Responsibilities|Collaborators|
|:---|:---:|
|Connects to permission changes done in the profile fragment|<a href="#ProfileFragment-User">ProfileFragment (User)</a>|
||<a href="#ProfileFragment-Organiser">ProfileFragment (Organiser)</a>||

### AllUsersAdapter
|Responsibilities|Collaborators|
|:---|:---:|
|Displays user list items.||
|Navigates to user's profile page after click.||

### AllEventsAdapter
|Responsibilities|Collaborators|
|:---|:---:|
|Displays event list items.||
|Navigates to event's page after click.||

### AllImagesAdapter
|Responsibilities|Collaborators|
|:---|:---:|
|Displays image list items.|<a href="#EventFragment">EventFragment </a>|
|Navigates a relevant page after click.|<a href="#ProfileFragment">ProfileFragment</a>|

### AllUsersFragment
|Responsibilities|Collaborators|
|:---|:---:|
|Displays all users in a list.|<a href="#AllUsersAdapter">AllUsersAdapter</a>|
|Navigates to profile pages with admin permissions.|<a href="#AllUsersDB">AllUsersDB</a>|

### AllEventsFragment
|Responsibilities|Collaborators|
|:---|:---:|
|Displays all events in a list.|<a href="#AllEventsAdapter">AllEventsAdapter</a>|
|Navigates to event pages with admin permissions|<a href="#AllEventsDB">AllEventsDB</a>|

### AllImagesFragment
|Responsibilities|Collaborators|
|:---|:---:|
|Displays all images in a list.|<a href="#AllImagesAdapter">AllImagesAdapter</a>|
|Navigates to relevant pages with admin permissions|<a href="#AllImagesDB">AllImagesDB</a>|

### AllImagesDB
|Responsibilities|Collaborators|
|:---|:---:|
|Queries DB for users, facilities, and events for images.|<a href="#DBHandler">DBHandler</a>|

### AllEventsDB
|Responsibilities|Collaborators|
|:---|:---:|
|Queries DB for events.|<a href="#DBHandler">DBHandler</a>|

### AllUsersDB
|Responsibilities|Collaborators|
|:---|:---:|
|Queries DB for users.|<a href="#DBHandler">DBHandler</a>|

# Facilities

### FaciltyPageModel
|Responsibilities|Collaborators|
|:---|:---:|
|Keeps name, profile-pic, location, email, phone number.|<a href="#FaciltyPageController">FaciltyPageController</a>|
|Stores id of the organizer that owns it||

### FaciltyPageController
|Responsibilities|Collaborators|
|:---|:---:|
|Allows the organizer to create or delete (only delete for admin)|<a href="#DBHandler">DBHandler</a>|
|Allows organizer to update information about the facility |<a href="#FaciltyPageController">FaciltyPageController</a>|
|Stores facility information in the database||

### FaciltyPageView
|Responsibilities|Collaborators|
|:---|:---:|
|Displays facility information on the app screen|<a href="#FaciltyPageController">FaciltyPageController</a>|
||<a href="#FaciltyPageModel">FaciltyPageModel</a>|

# Accounts and Permissions
### Account
|Responsibilities|Collaborators|
|:---|:---:|
|Stores profile information (Name, Pronouns, Email, Phone number, picture)|<a href="#AccountPageController">AccountPageController</a>|
|Manages roles user has|
|Connects account to device ID for easy sign in|

### AccountPageController
|Responsibilities|Collaborators|
|:---|:---:|
|Allows user to update roles|<a href="#AccountPageModel">AccountPageModel</a>|
|Allows user to update profile informations|<a href="#DBHandler">DBHandler</a>|
|Updates Account information in the database||

### ProfileDB
|Responsibilities|Collaborators|
|:---|:---:|
|Gets user by accountID|<a href="#DBHandler">DBHandler</a>|
|Deletes user by accountID||

### ProfileFragment (User)
|Responsibilities|Collaborators|
|:---|:---:|
|Displays profile information on the app screen|<a href="#ProfileDB">ProfileDB</a>|

### ProfileFragment (Organiser)
|Responsibilities|Collaborators|
|:---|:---:|
|Displays profile information on the app screen|<a href="#AccountPageController">AccountPageController</a>|
|Displays facility information on the app screen|<a href="#AccountPageController">AccountPageController</a>|
||<a href="#AccountPageModel">AccountPageModel</a>|

### NewUserFragment (User)
|Responsibilities|Collaborators|
|:---|:---:|
|Displays an empty form so a new user can register |<a href="#AccountPageController">AccountPageController</a>|
|Allow user to upload an image|<a href="#AccountPageController">AccountPageController</a>|
||<a href="#AccountPageModel">AccountPageModel</a>|

### AccountPageEditView 
|Responsibilities|Collaborators|
|:---|:---:|
|Displays allows editing of the profile information|<a href="#AccountPageController">AccountPageController</a>|
|Allow user or organiser to upload or delete image|<a href="#AccountPageController">AccountPageController</a>|
||<a href="#AccountPageModel">AccountPageModel</a>|


### UserPermissionModel
|Responsibilities|Collaborators|
|:---|:---:|
|Allows users to join events|<a href="#EventPageController">EventPageController</a>|
|Join events based on QR codes||


### OrganizerPermissionModel
|Responsibilities|Collaborators|
|:---|:---:|
|Create event|<a href="#EventPageView">EventPageView</a>|
|Edit associated event|<a href="#EventPageEditView">EventPageEditView</a>|
|Create and store QR code hash data in the database|<a href="#FaciltyPageController">FaciltyPageController</a>|
|Create and manage a facility ||
|Manage a lottery for an event||


### AdminPermissionModel
|Responsibilities|Collaborators|
|:---|:---:|
|Browse all events|<a href="#AllPageView">AllPageView</a>|
|Remove selected event|
|Remove hash data associated with an event|
|Browse all profiles|
|Browse all images|
|Remove any images|
|Remove facilites|

# Viewing Entrants
### ViewEntrantsFragment
|Responsibilities|Collaborators|
|:---|:---:|
|Holds the list of entrants for the selected event|<a href="#EntrantArrayAdapter">EntrantArrayAdapter</a>|
|Deals with filtering entrants based on status (from database)|<a href="#Entrant">Entrant</a>|
||<a href="#DBConnector">ViewEntrantDB</a>|

### EntrantArrayAdapter
|Responsibilities|Collaborators|
|:---|:---:|
|Takes an Entrant's attributes and specifies them in the list layout|<a href="#ViewEntrantsFragment">ViewEntrantsFragment</a>|
||<a href="#Entrant">Entrant</a>|
||<a href="#ViewEntrantDB">ViewEntrantDB</a>|

### ViewSingleEntrantFragment
|Responsibilities|Collaborators|
|:---|:---:|
|Displays a selected entrant's status and attributes|<a href="#ViewEntrantsFragment">ViewEntrantsFragment</a>|
|Gets display info from corresponding account|<a href="#Entrant">Entrant</a>|
|Changes status depending on user input|<a href="#ViewEntrantDB">ViewEntrantDB</a>|
||<a href="#Account">Account</a>|
||<a href="#Event">Event</a>|

### ViewEntrantDB
|Responsibilities|Collaborators|
|:---|:---:|
|Querie Event and Account data used to display the list|<a href="#DBHandler">DBHandler</a>|

# Database

### DBHandler
|Responsibilities|Collaborators|
|:---|:---:|
|The parent handler that gives all the child handlers the ability to query data||
|Handles notifications for updates in the database||