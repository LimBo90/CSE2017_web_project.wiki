##  Edit user details
* Extends: View user details
* Preconditions: authorized logged in user 
* Steps:
 1. User request to edit details 
 2. The application show the edit form
 3. User edit his details and submits these edits 
 4. system check for user authorization then save the edits
* Post-conditions: User changed his account details 
* Abnormal Path: 
  * If not authorized user edit button will not appear
  * If not authorized user types the url directly will get error message and will not be able to edit another user account