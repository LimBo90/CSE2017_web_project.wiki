## U9: Edit user details
* Extends: View user details
* Preconditions: authorized logged in user 
* Steps:
 1. User press on edit details button in the show page (which only appears to the user with the same id as)
 2. The application render the edit view showing the edit form
 3. User edit his details and submits these edits 
 4. system check for user authorization then save the edits
* Post-conditions: User changed his account details 
* Abnormal Path: 
               * If not authorized user edit button will not appear
               * If not authorized user types the url directly will get error message "you're authorized to edit information  of this user" and redirected to the root of the application (documents/index)