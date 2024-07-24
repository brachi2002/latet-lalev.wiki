#  High Level Architecture 

Client Tier:

User: Interacts with the application.
Application: The mobile app used by volunteers and staff.
Server Tier:

Firebase: The backend server managing requests and data.
Services Tier:

Authentication: Handles user login and authentication.
Firestore DB: Manages data storage and retrieval.
Storage: Stores files and media.
Data Flow:

User interacts with the Application.
The Application communicates with Firebase.
Firebase handles Authentication.
Firebase reads/writes data to Firestore DB.
Firebase stores/retrieves files from Storage.
