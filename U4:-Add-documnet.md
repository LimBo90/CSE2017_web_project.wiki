## Add document
* Extends: Sign-In
* Preconditions: Logged in user
* Steps:
 1. User press add new document button
 2. System render new document view loading the upload form
 3. Adding the required file to upload and name for it
 4. system saves the new document and assign it to the up-loader user
* Post-conditions: User uploaded new PDF document and saved in database
* Abnormal Path:
 * If file name not present or not between 8..25 characters
 * If file attachment not present 
 * If description is too long >  125 characters
 * In any of the previous conditions the system re-render the new form with error message explaining the problem   