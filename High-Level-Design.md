
## Register

```mermaid
sequenceDiagram
    actor User
    participant RP as Registration Page
    participant LP as Login Page
    participant DS as Django Server
    participant DB as Database
    User ->> RP: Enter details
    activate RP
    RP -->> RP: Validation
    activate DS
    RP ->> DS: Submit details
    DS -->> DS: Validation
    DS ->> DB: Check if user exists
    activate DB
    alt user exists
    		DB ->> DS: Yes
        DS ->> RP: ERROR: User already exists
        RP -->> RP: Redirect to Register page
    else user doesn't exist
        DB ->> DS: No
        DS ->> DB: Add user
        DB ->> DS: User added
        deactivate DB
        DS ->> RP: Register success
        deactivate DS
        RP ->> LP: Redirect to Login page
    end
		deactivate RP
		
```



## Profile Page

```mermaid
sequenceDiagram
    actor User
    participant PP as Profile Page
    participant JB as Job Board
    participant DS as Django Server
    participant DB as Database
    User ->> JB: Click profile
    activate JB
    JB ->> DS: Submit user key
    activate DS
    DS ->> DB: Check if user exists
    activate DB
    alt user exists
    		DB ->> DS: User info
    		DS ->> PP: Display userinfo
    		deactivate JB
    		activate PP
        PP ->> User: View user info
    else user doesn't exist
        DB ->> DS: 404 Error
        DS ->> JB: 404 Error
    end
    
    User ->> PP: Update info
    PP -->> PP: Validate
    PP ->> DS: Validated user info
    DS ->> DB: Update info in database
    DB ->> DS: ACK
    deactivate DB
    DS ->> PP: Display updated user info
    deactivate DS
    PP ->> User: View updated user info
    deactivate PP
    
    

```



## Post a job(draft)

```mermaid
sequenceDiagram
    actor User as Organization User
    participant P as Hire Page
    participant CB as Chatbox
    participant DS as Django Server
    participant DB as Database
    User ->> P: Enter job details
    activate P
    P -->> P: Validation
    P ->> DS: Submit details
    activate DS
    DS -->> DS: Validation
    DS ->> DB: Add job to database
    activate DB
    DS ->> DB: Query volunteers with similar background
    DB ->> DS: Volunteer dataset
    deactivate DB
    DS ->> P: Show recommended volunteers
    deactivate DS
    User ->> P: Make connection
    P ->> CB: Create chatroom with volunteers
		deactivate P
		
```

