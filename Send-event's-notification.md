## **Use Case:** Send event's notification

**Primary Actor:** 
* Time

**Level:** 
* -

**Brief:**
*The time passed out. The system sends a notification to the user alerting that the event is near.

**Stakeholders:** 
* The admins want clients to know that the event is near.
* The user wants to be remembered that the event is near.

**Postconditions**
* -

**Minimal Guarantees:**
* -

**Success Guarantees:**
* The user is notified about the event.

**Preconditions:**
* -

**Triggers:**
* The time to the event is less than the defined time (e.g. 1 hour before the event).
  
**Basic flow:**
1. The system sends a notification to the user alerting that the event is near. 

**Extensions:**

*-

* 1a. If possible, background notifications are available.