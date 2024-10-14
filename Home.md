## Object-Oriented Analysis:

## Entrant
| **Responsibilities**              | **Collaborators**                | 
|-----------------------------------|----------------------------------|
| Join/Leave waiting list for specific event  | Event            | 
| Provide/update personal information such as name, email and optional phone number   | Server                             |
| Upload/Update profile picture    | QRCode         |
| Receive notifications about registration status and other relevant event updates  | Camera         |
| Accept or decline invitations to participate in events    |          |
| View event details or sign up for events by scanning QR codes    |           |
| Be identified by the device to avoid username/password input    |          |

| **Description**              |       
|-----------------------------------|
|This class represents an entrant in the system |


## Organizer
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Create a new event and generate a unique QR code that links to event details     | Server    |
| Store hash data of the generated QR code in my database              |      QRCode                       |
| View and manage the list of entrants for an event        |  Event             |
| Set event capacity limits for waiting lists     |Camera     |
| Upload, update event posters to provide visual information              | Entrant       |
| Send notifications to entrants about registration and waitlist updates        | |
| Manage lists of chosen, canceled, and enrolled entrants |  |

| **Description**              |       
|-----------------------------------|
|This class represents an entrant in the system |


## Admin
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Remove events            |  Event                               |
| Remove profiles          | Entrant                               |
| Remove images        | Server, Camera                   |
| Remove QR data             | Server, QRCode                               |
| Browse events, profiles, and image        | Entrant, Server, Camera                   |
| Remove facilities that violate app policy       | Server, Event                 |

| **Description**              |       
|-----------------------------------|
|This class represents an entrant in the system |


## Server
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Stores entrant account details            | Entrant                               |
| Manages security       | Admin                              |
| Stores images, QR data     | Camera,  QRCode                 |
| Stores events      | Events                   |

| **Description**              |       
|-----------------------------------|
|This class represents an entrant in the system |


## QRCode
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Scannable QR Code        | Camera   |
| Has content that can be hashed by HashSystem             | Entrant    |


| **Description**              |       
|-----------------------------------|
|This class represents an entrant in the system |

## Camera
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Scans QR Code            | QRCode                              |
| Upload profile picture or event images  | Entrant, Event                              |

| **Description**              |       
|-----------------------------------|
|This class represents an entrant in the system |

## Event
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
|          |                             |
|   |                              |
|      |                  |
|     |                  |

| **Description**              |       
|-----------------------------------|
|This class represents an entrant in the system |






