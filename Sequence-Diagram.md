(work in progress)

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
sequenceDiagram
    participant web as Frontend
    participant app as App
    participant account as MSAL
    participant search as Azure Cognitive Search
    participant llm as Azure OpenAI
    participant db as MongoDB

    Note over web,db: The user must be logged in to use chat
    web->>+account: Logs in using credentials

    alt Credentials not found
        account->>web: Invalid credentials
    else Credentials found
        account->>-web: Successfully logged in
        web->>app: Authenticate with backend
        app->>db: Load user session
        db->>app: Successfully loaded user session
        app->>web: Display landing page
        Note over web,db: When the user is authenticated, they can use chat
        web->>+app: Load conversation history
        app->>+db: Retrieve user conversations
        alt History not found
            db->>+app: No results
            app->>+web: Display message that there is no history
        else History found
            db->>+app: List of conversations
            app->>+web: Display conversation history
        end
        alt Start new conversation
            web->>+app: Create new conversation
            app->>+db: Create conversation
            db->>+app: Return conversation
        else Load previous conversation
            web->>+app: Request messages for conversation
            app->>+db: Retrieve chat messages for conversation
            alt Messages not found
                db->>+app: Messages not found
                app->>+web: Messages not found
            else Messages found
                db->>+app: Return list of messages
                app->>+web: Display chat messages
            end
        end 
        web->>+app: Submit new chat message
        app->>+db: Save conversation
        alt Conversation not saved
            db->>+app: Unable to save conversation
            app->>+web: Return error message
        else Conversation saved
            db->>+app: Saved conversation
        end
        app->>+db: Fetch user profile information
        alt Unable to retrieve user profile
            db->>+app: Unable to retrieve user profile
        else Successfully retrieve user profile
            db->>+app: Return user profile
        end
        app->>+llm: Request search query string
        alt Unable to generate search query
            llm->>+app: Raise exception
            app->>+web: Return error message
        else Successfully generated search query
            llm->>+app: Return search string
        end
        app->>+search: Request relevant docs
        alt Unable to retrieve docs
            search->>+app: Raise exception
            app->>+web: Return error message
        else Successfully retrieved docs
            search->>+app: Successfully retrieved relevant docs
        end
        app->>+llm: Request response to question based in docs
        alt Unable to generate response
            llm->>+app: Raise exception
            app->>+web: Return error message
        else Successfully generated response
            llm->>+app: Successfully generated response
        end
        app->>db: Save conversation
        alt Conversation not saved
            db->>+app: Unable to save conversation
            app->>+web: Return error message
        else Conversation saved
            db->>+app: Saved conversation
        end 
        app->>+web: Return response 
    end
```
