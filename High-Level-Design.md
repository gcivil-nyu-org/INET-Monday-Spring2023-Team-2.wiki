# High Level Design

## Register

```mermaid
sequenceDiagram
    actor User
    participant RP as Registration Page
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
    else user not exists
        DB ->> DS: No
        DS ->> DB: Add user
        DB ->> DS: User added
        deactivate DB
        DS ->> RP: Register sussess
        deactivate RP
        RP -->> RP: Redirect to Login page
    
    end
    deactivate DS
```

