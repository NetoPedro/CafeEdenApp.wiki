**Use Case:** Send an email (Using a formulary)

**Primary Actor:** 
* User (Isn't needed to be a registered user)

**Level:** 
* Regular User.

**Brief: **

The user initiates the process to send an email. The System shows a formulary and requires some info (e.g. Email , Content ). The user inserts the info. The system validates and send the email.

**Stakeholders:** 

The admins wanna know the opinion and every pertinent information from the user.
The user wanna send his opinion and every pertinent information to the admins.

**Postconditions**

**Minimal Guarantees:**

**Success Guarantees:**

An emails as been sent by the system , to the Admins.

**Preconditions:**

**Triggers:**
The user indicates his will of send an email to Admins.

  
**Basic flow:**

The system provides a new formulary with the some blank areas. 
The user fill the blank areas with the info required.
The system validates the info and send the email.

**Extensions:**

 *a. The user cancels the operation:
 1.The use case ends.

 3a.The inserted info isn't valid:
 The system allows the user to change the info.