>## template class
>|Responsibilities|Collaborators|
>|:---:|:---:|
>|Resp1|<a href="#template-class-2">Template Class 2</a>|
>
>## template class 2
>|Responsibilities|Collaborators|
>|:---:|:---:|
>|Resp1||



# Accounts and Permissions
### AccountModel
|Responsibilities|Collaborators|
|:---:|:---:|
|||

### AccountController
|Responsibilities|Collaborators|
|:---:|:---:|
|||


### AccountView 
|Responsibilities|Collaborators|
|:---:|:---:|
|||


### AccountEditView 
|Responsibilities|Collaborators|
|:---:|:---:|
|||

### UserPermissionModel
|Responsibilities|Collaborators|
|:---:|:---:|
|||

### UserEventLinker
|Responsibilities|Collaborators|
|:---:|:---:|
|||


### OrganizerPermissionModel
|Responsibilities|Collaborators|
|:---:|:---:|
|||


### AdminPermissionModel
|Responsibilities|Collaborators|
|:---:|:---:|
|Browse all events|<a href="#EventListModel">EventListModel</a>|
|Remove selected event|someAllaccountsList| <!--- THIS NEEDS TO BE CHANGED ONCE WE GIFTS OUT THE ACCOUNTS LIST --->
|Remove hash data associated with an event|someAllaccountsList| <!--- THIS NEEDS TO BE CHANGED ONCE WE GIFTS OUT THE ACCOUNTS LIST --->
|Browse all profiles|<a href="#OrganizerPermissionModel">OrganizerPermissionModel</a>| <!--- This is needed to disassociate the facility from an organizer --->
|Browse all images|<a href="#FaciltyModel">FaciltyModel</a>|
|Remove any images|
|Remove facilites|