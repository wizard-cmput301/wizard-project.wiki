
## Entrant
| **Responsibilities**              | **Collaborators**                | 
|-----------------------------------|----------------------------------|
| Join/Leave waiting list for specific event  | Event,Server. QRCode,  Organizer   | 
| Provide/update personal information such as name, email and optional phone number   |                             |
| Upload/Update profile picture    |         |
| Receive notifications about registration status and other relevant event updates  | |
| Accept or decline invitations to participate in events    |          |
| View event details or sign up for events by scanning QR codes    |           |
| Be identified by the device to avoid username/password input    |          |

| **Description**              |       
|-----------------------------------|
|The Entrant class represents an entrant; they are able to interact with events held by organizers as well as update their personal information.|


## Organizer
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Create a new event and generate a unique QR code that links to event details     | Server,QRCode,Event,Entrant  |
| Store hash data of the generated QR code in my database              |                            |
| View and manage the list of entrants for an event        |              |
| Set event capacity limits for waiting lists     |      |
| Upload, update event posters to provide visual information              | |
| Send notifications to entrants about registration and waitlist updates        | |
| Manage lists of chosen, canceled, and enrolled entrants |  |

| **Description**              |       
|-----------------------------------|
| The Organizer class is able to create and manage events. |


## Admin
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Remove events            |  Event,Entrant,Server,QRCode                             |
| Remove profiles          |                               |
| Remove images        |               |
| Remove QR data             |                               |
| Browse events, profiles, and image        | |
| Remove facilities that violate app policy       |         |

| **Description**              |       
|-----------------------------------|
| The Admin class handles the system-level controls. They are able to remove events, profile and facilities. |


## Server
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Stores entrant account details            | Entrant,Admin, Event,  Organizer                            |
| Manages security       |                              |
| Stores images, QR data     |                 |
| Stores events      | |

| **Description**              |       
|-----------------------------------|
| The Server class stores all the important information of the entrants as well as the events. |


## QRCode
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Scannable QR Code        | Server,Organizer,Entrant|
| Has content that can be hashed by HashSystem             | |
| Provide event details or allow sign-up when scanned             | |


| **Description**              |       
|-----------------------------------|
| The QRCode class handles the generation and management of QR codes. |


## Event
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Store event details        |     System, Organizer        |
|  Provide visual information through event posters |     |

| **Description**              |       
|-----------------------------------|
| The Event class stores important information about events and displays promotional event posters for the entrants.|






