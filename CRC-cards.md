>## template class
>|Responsibilities|Collaborators|
>|:---|:---:|
>|Resp1|<a href="#template-class-2">Template Class 2</a>|
>
>## template class 2
>|Responsibilities|Collaborators|
>|:---|:---:|
>|Resp1||

# Events
### EventModel

### EventController

### EventView 

### EventEditView 

### EventOrganizerView 

### EventListModel 

### EventListController

### EventListView 

# Facilities

### FaciltyModel

### FaciltyController

### FaciltysView

# Accounts and Permissions
### AccountModel
|Responsibilities|Collaborators|
|:---|:---:|
|Stores profile information (Name, Pronouns, Email, Phone number, picture)|
|Manages roles user has|
|Connects account to device ID for easy sign in|

### AccountController
|Responsibilities|Collaborators|
|:---|:---:|
|Allows user to update roles|<a href="#AccountModel">AccountModel</a>|
|Allows user to update profile informations||


### AccountView 
|Responsibilities|Collaborators|
|:---|:---:|
|Displays profile information on the app screen|<a href="#AccountModel">AccountModel</a>|


### AccountEditView 
|Responsibilities|Collaborators|
|:---|:---:|
|Displays allows editing of the profile information|<a href="#AccountModel">AccountModel</a>|

### UserPermissionModel
|Responsibilities|Collaborators|
|:---|:---:|
|Allows users to join events|<a href="#EventController">EventController</a>|
|Join events based of QR codes||


### OrganizerPermissionModel
|Responsibilities|Collaborators|
|:---|:---:|
|||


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