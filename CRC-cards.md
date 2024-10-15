# Event Page
### EventPageModel
|Responsibilities|Collaborators|
|:---|:---:|
|Keeps poster, qr-code hashcode, event description, waitlist max size, organizer-ID, location|EventController|
|Keeps entrants with their user-ID, status (signed-up/invited/etc.), and location||

### EventPageController
|Responsibilities|Collaborators|
|:---|:---:|
|Sends notification to entrants: selected/canceled/waitlisted/etc. (Organizer)|EventPageModel|
|Add/remove/update entrants (Organizer)|EventPageView|
|Runs lottery: initial draw/replacement/etc. (Organizer)|DBHandler|
|Accept or decline invitation (User)||
|Delete event (Admin)||
|Change information regarding event (Organizer/Admin)||

### EventPageView
|Responsibilities|Collaborators|
|:---|:---:|
|Displays poster, event name, description, date, time, location, qr-code|EventPageController|
|Button for accessing organizer's facility profile||
|Displays relevant event actions for current permissions||

### EventPageEditView
|Responsibilities|Collaborators|
|:---|:---:|
|Edit fields for poster, event name, description, date, time, location|EventPageController|

# My Events Page
### MyEventsPageModel
|Responsibilities|Collaborators|
|:---|:---:|
|Keeps user-ID|MyEventsPageController|
|Keeps events associated with the user-ID||
|Keeps status of each event (waitlisted/signed-up/etc.)||

### MyEventsPageController
|Responsibilities|Collaborators|
|:---|:---:|
|Queries for events associated with user-ID|MyEventsPageModel|
|Updates statuses|MyEventsPageView|
||DBHandler|

### MyEventsPageView
|Responsibilities|Collaborators|
|:---|:---:|
|Shows list of events invited/signed-up/waitlisted|MyEventsPageController|

# Facilities

### FaciltyPageModel
|Responsibilities|Collaborators|
|:---|:---:|
|Keeps name, profile-pic, location, email, phone number.|FaciltyPageController|

### FaciltyPageController
|Responsibilities|Collaborators|
|:---|:---:|
|Allows user to update roles||
|Allows user to update profile informations||

### FaciltyPageView
|Responsibilities|Collaborators|
|:---|:---:|
|Displays facility information on the app screen||

# Accounts and Permissions
### AccountPageModel
|Responsibilities|Collaborators|
|:---|:---:|
|Stores profile information (Name, Pronouns, Email, Phone number, picture)|
|Manages roles user has|
|Connects account to device ID for easy sign in|

### AccountPageController
|Responsibilities|Collaborators|
|:---|:---:|
|Allows user to update roles|<a href="#AccountModel">AccountModel</a>|
|Allows user to update profile informations||


### AccountPageView 
|Responsibilities|Collaborators|
|:---|:---:|
|Displays profile information on the app screen|<a href="#AccountModel">AccountModel</a>|

### AccountPageEditView 
|Responsibilities|Collaborators|
|:---|:---:|
|Displays allows editing of the profile information|<a href="#AccountModel">AccountModel</a>|


### UserPermissionModel
|Responsibilities|Collaborators|
|:---|:---:|
|Allows users to join events|<a href="#UserEventLinker">UserEventLinker</a>|
|Join events based of QR codes||


### OrganizerPermissionModel
|Responsibilities|Collaborators|
|:---|:---:|
|Create event||
|Edit associated event||
|Create and store QR code hash data in the database||
|Create and manage a facility |<a href="#FaciltyController">FaciltyController</a>|
|Manage a lottery for an event|<a href="#EventOrganizerView">EventOrganizerView</a>|


### AdminPermissionModel
|Responsibilities|Collaborators|
|:---|:---:|
|Browse all events|<a href="#EventListModel">EventListModel</a>|
|Remove selected event|someAllaccountsList| <!--- THIS NEEDS TO BE CHANGED ONCE WE GIFTS OUT THE ACCOUNTS LIST --->
|Remove hash data associated with an event|someAllaccountsList| <!--- THIS NEEDS TO BE CHANGED ONCE WE GIFTS OUT THE ACCOUNTS LIST --->
|Browse all profiles|<a href="#OrganizerPermissionModel">OrganizerPermissionModel</a>| <!--- This is needed to disassociate the facility from an organizer --->
|Browse all images|<a href="#FaciltyModel">FaciltyModel</a>|
|Remove any images|
|Remove facilites|

# Database

### DBConnector
|Responsibilities|Collaborators|
|:---|:---:|
|Connects to the Firestore database||

### DBHandler
|Responsibilities|Collaborators|
|:---|:---:|
|Contains functionality to query the Firestore database with add/remove/update ddocuments|<a href="#DBConnector">DBConnector</a>|
|Handles notifications for updates in the database||