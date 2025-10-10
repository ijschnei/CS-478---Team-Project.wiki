# Class Diagram:

This section shows both the high-level component design and the detailed class relationships for our **Event Planner Project: Feier**.

<img alt="Feier_UML" src="https://github.com/user-attachments/assets/630d6eab-b81e-4358-80ce-efc1558304d4" />

## Class Diagram Information:

This sections explains how the main components of the Event Planner system interact.
- **Controllers:** handle incoming HTTP requests and coordinate the data flow between services and models.
- **Services:** (EventService, UserProfileService, etc.) contain business logic for managing events, user profiles, and RSVPs.
- **Repositories / Data Context:** handle persistence in the SQL Server database.
- **DTOs:** are used for transferring data between layers (e.g., from controller to frontend).
- **Views (HTML/CSS):** display the data to users and interact with controllers through Razor or API calls.

### 5 Main UML Classes:
- **UserProfile (Users):** Stores user info such as email, name, and preferences.
- **Event:** Represents events created by users, includes details like title, date, and location.
- **EventAttendee:** Links users and events; tracks RSVP status.
- **EventService:** Handles business logic for event creation, updates, and deletion.
- **UpdateRSVP(DTO):** Transfers RSVP data between backend and frontend.

## Component Diagram:

This diagram represents the high-level architecture of our Event Planner Project: Feier, showing how the main system components interact with one another.

<img width="260" height="1051" alt="Feier Component Diagram" src="https://github.com/user-attachments/assets/1e2b676f-ffa5-4207-b68a-5bb8da1521bf" />

## Component Diagram Information:

This section represents the high-level structure of the Feier Event Planner System, showing how the main system components interact with each other.
- **Frontend (Views/UI):** Built using HTML, CSS, and Bootstrap for user interaction. Users can register, log in, view events, and RSVP.
- **Controllers (ASP.NET MVC):** Serve as intermediaries between the frontend and backend services. They receive user requests, process data through services, and return results.
- **Services Layer:** Contains business logic — for example, the EventService manages event scheduling and attendee data, while the UserProfileService manages user information and preferences.
- **Data Layer (Models + Entity Framework):** Handles data storage and retrieval from SQL Server using Entity Framework Core.
- **Database:** Stores users, events, RSVPs, and other related information.
- **External APIs (optional):** Can integrate with Eventbrite, weather, or map APIs for event data and suggestions.