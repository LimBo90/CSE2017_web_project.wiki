Actor: Member

Preconditions: None

Steps:

1. Member request password reset and supply his email 
2. an email is sent containing a link for the user to reset his password
3. user clicks on the link which redirect him to a form where he can provide the new password
Post-conditions: user password changed

Abnormal Paths:

1. If the user enters an email that's not associated with any user, the email is not sent and notify the user that he entered invalid email.
2. Link expires after 2 hours.
