django.test.LiveServerTestCase with serialized_rollback = True
```mermaid
sequenceDiagram
    participant Test as Test Function
    participant Fixture as live_server Fixture
    participant Server as LiveServer Thread
    participant DB as Database

    Note over DB: Test Run Starts
    DB->>DB: Create Database
    DB->>DB: Run Migrations

    Note over Test,DB: Test Execution Begins
    Test->>Fixture: Request live_server fixture
    activate Fixture
    
    Fixture->>DB: Serialize database to JSON
    DB-->>Fixture: Database JSON
    Note over Fixture: Store JSON in memory
    
    Fixture->>Server: Start LiveServer Thread
    activate Server
    Server-->>Fixture: Server Ready
    Fixture-->>Test: Return server URL

    Note over Test: Test code executes
    Test->>DB: Begin transaction
    activate DB
    
    Test->>Server: Make HTTP requests
    Server-->>Test: HTTP responses
    
    Test->>DB: Rollback transaction
    deactivate DB

    Note over Test: Test Completes
    Test->>Fixture: Exit test function
    
    Fixture->>Server: Shutdown server
    deactivate Server
    
    Fixture->>DB: Flush database
    
    Note over Fixture: Retrieve stored JSON
    Fixture->>DB: Restore database from JSON
    deactivate Fixture

    Note over Test,DB: Test Run Ends
```