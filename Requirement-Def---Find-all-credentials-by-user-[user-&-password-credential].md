## _**Description**_
The user needs to get all his credentials

* Inputs
  * User identifier is required, for the web layer the **JWT** is required.
  * Paging parameters are required (Verify the Paging section from the General standards Page).
  * Not other parameters are allowed for this functionality, not filters.

* Output
  * A list of credentials with all the fields (Password, User Name, Credential Name, Creation Date, Credential Id)
  * When there are no credentials, the system will return an empty array
  * When A error is generated error message and error code (Review the error handling section on this page)
  

* No functional requirement
  * The retry and circuit breaker approach should be applied to this functionality as described in **retry and circuit breaker** section at the General standards Page
  * A event should be registered in the audit event module.
  * 
    

  