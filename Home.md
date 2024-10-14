## Object-Oriented Analysis:

## Entrant
| **Responsibilities**              | **Collaborators**                | 
|-----------------------------------|----------------------------------|
| Join/Leave waiting list for specific event  | Event            | 
| Provide/update personal information such as name, email and optional phone number   | Server                             |
| Upload/Update profile picture    | QRCode         |
| Receive notifications about registration status and other relevant event updates  | Organizer |
| Accept or decline invitations to participate in events    |          |
| View event details or sign up for events by scanning QR codes    |           |
| Be identified by the device to avoid username/password input    |          |

| **Description**              |       
|-----------------------------------|
|The Entrant class represents an entrant; they are able to interact with events held by organizers as well as update their personal information.|


## Organizer
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Create a new event and generate a unique QR code that links to event details     | Server    |
| Store hash data of the generated QR code in my database              |      QRCode                       |
| View and manage the list of entrants for an event        |  Event             |
| Set event capacity limits for waiting lists     |Entrant       |
| Upload, update event posters to provide visual information              | |
| Send notifications to entrants about registration and waitlist updates        | |
| Manage lists of chosen, canceled, and enrolled entrants |  |

| **Description**              |       
|-----------------------------------|
| The Organizer class is able to create and manage events for the entrants to see  |


## Admin
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Remove events            |  Event                               |
| Remove profiles          | Entrant                               |
| Remove images        | Server               |
| Remove QR data             | QRCode                               |
| Browse events, profiles, and image        | |
| Remove facilities that violate app policy       |         |

| **Description**              |       
|-----------------------------------|
| The Admin class handles the system-level controls. They are able to remove events, profile and facilities |


## Server
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Stores entrant account details            | Entrant                               |
| Manages security       | Admin                              |
| Stores images, QR data     |Event                  |
| Stores events      | Organizer |

| **Description**              |       
|-----------------------------------|
| The Server class stores all the important information of the entrants as well as the events |


## QRCode
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Scannable QR Code        | Server|
| Has content that can be hashed by HashSystem             | Organizer |
| Provide event details or allow sign-up when scanned             | Entrant |


| **Description**              |       
|-----------------------------------|
| The QRCode class handles the generation and management of QR codes |


## Event
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Store event details        |     System            |
|  Provide visual information through event posters |  Organizer   |

| **Description**              |       
|-----------------------------------|
| The Event class stores important information about events and displays promotional event posters for the entrants |






