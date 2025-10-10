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
- **Models:** the core building blocks of the app — they represent your data and how everything connects.
- **User / IdentityUser:** holds account and login info for each person.
- **UserProfile:** stores extra details like display name, bio, and social links.
- **Event:** the main model that represents each event’s details — name, date, time, description, and more.
- **EventAttendees:** keeps track of who’s attending which event and their RSVP status.
- **EventCategory & Mapping:** organizes events by type (like Music, Sports, etc.) and connects them to multiple categories.
- **EventTheme:** adds a design or style theme to events (colors, images, etc.).
- **EventCustomFields:** lets users add their own custom questions or fields for each event.
- **Messages:** allows users to send messages to each other, especially related to events.
- **Database Context:** the bridge between the code and the SQL database — it stores and retrieves all the models and their relationships.
- **Interfaces:** define what each service should do (like how to handle events or messages), helping keep the project organized and consistent.
- **Helpers / Utilities:** handle small but important tasks like file uploads, formatting dates, or cleaning up data.
- **Authentication & Authorization:** manages logins, registrations, and permissions so users can securely access their accounts.
- **ViewModels:** combine multiple pieces of data into one package that’s easier to show on a webpage (like event details or dashboards).
- **Validation:** checks user input to make sure it’s correct and complete before saving (like required fields or valid emails).
- **Logging & Error Handling:** keeps track of errors or important actions so developers can fix problems and monitor what’s happening behind the scenes.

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